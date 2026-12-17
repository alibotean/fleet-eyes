# Implementation Specification: ESP32-S3 Ethernet Thin Client & x86_64 Go Sender

**Architecture:** Thin-Client Framebuffer Push  
**Display:** Waveshare 10.85" B/W e-Paper HAT+ (SKU `29790`, `1360 × 480`, 1-bit)  
**Thin Client (2×, one per rack):** Waveshare `ESP32-S3-POE-ETH` (W5500 Ethernet + IEEE 802.3af PoE)  
**Renderer / Sender:** Single static Go binary (`linux/amd64`) running on an existing rack node (Radxa X4 Intel N100 or HP MicroServer Gen8 Intel Xeon).

---

## 1. System Architecture

All API polling, JSON parsing, font rasterization, layout math, and dirty-zone diffing happen on the x86_64 server. The ESP32-S3 is a stateless, zero-maintenance framebuffer receiver that accepts raw 1-bit pixel payloads over Ethernet and clocks them directly to the e-Paper display via SPI.

```text
+------------------------------------------+
|  Rack Server (Radxa X4 N100 / Gen8 Xeon) |
|  [ Go Sender Service (linux/amd64) ]     |
|   1. Poll Cluster Monitoring API (HTTP)  |
|   2. Render 1360x480 1-bit Canvas        |
|   3. Diff against Previous Frame Zones   |
|   4. Push Binary Frame over TCP:9100     |
+--------------------+---------------------+
                     |
           100M Ethernet (PoE)
                     |
     +---------------+---------------+
     |                               |
+----v------------------------+ +----v------------------------+
| Rack 1: ESP32-S3-POE-ETH    | | Rack 2: ESP32-S3-POE-ETH    |
|  - W5500 Eth (SPI2_HOST)    | |  - W5500 Eth (SPI2_HOST)    |
|  - EPD Driver (SPI3_HOST)   | |  - EPD Driver (SPI3_HOST)   |
|  - 81.6 KB Static RX Buffer | |  - 81.6 KB Static RX Buffer |
+----+------------------------+ +----+------------------------+
     | 10-Pin SPI (CS_M/CS_S)        | 10-Pin SPI (CS_M/CS_S)
+----v------------------------+ +----v------------------------+
| Waveshare 10.85" B/W EPD    | | Waveshare 10.85" B/W EPD    |
+-----------------------------+ +-----------------------------+
```

---

## 2. Hardware Wiring & Pinout (`ESP32-S3-POE-ETH` → SKU `29790`)

The Waveshare `ESP32-S3-POE-ETH` uses `SPI2_HOST` internally for the W5500 Ethernet controller. **Do not share this SPI bus with the e-Paper display.** Assign the e-Paper HAT+ 10-pin MX1.25 cable to **`SPI3_HOST`** using free GPIOs.

| EPD HAT+ Pin | Direction (ESP32) | Function | Recommended ESP32-S3 GPIO | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `VCC` | Power | 3.3 V or 5 V supply | `3V3` (or `5V`) | HAT+ has onboard level shifter |
| `GND` | Power | Ground | `GND` | Common ground |
| `CLK` | Output (`SPI3`) | SPI Clock | `GPIO 18` | 4–10 MHz SPI clock |
| `DIN` | Output (`SPI3`) | SPI MOSI | `GPIO 17` | Data to EPD |
| `CS_M` | Output | Left Controller CS (`0..679`) | `GPIO 16` | Active LOW |
| `CS_S` | Output | Right Controller CS (`680..1359`) | `GPIO 15` | Active LOW |
| `DC` | Output | Data / Command select | `GPIO 7` | HIGH = Data, LOW = Command |
| `RST` | Output | Hardware Reset | `GPIO 6` | Active LOW |
| `BUSY` | Input | Busy status | `GPIO 5` | Wait until idle (check Waveshare polarity) |
| `PWR` | Output | Panel power enable | `GPIO 4` | Set HIGH before init, LOW on deep sleep |

*(Verify exact free GPIOs against your specific revision of the `ESP32-S3-POE-ETH` pinout schematic to avoid strapping pins or W5500/PoE reserved pins.)*

---

## 3. Binary Wire Protocol (TCP Port `9100`)

A lightweight, length-prefixed binary protocol over raw TCP keeps ESP32 memory usage deterministic and eliminates HTTP/JSON parsing overhead.

### 3.1 Request Frame Format (Sender → ESP32)

All multi-byte integers are **Little-Endian**.

| Offset | Size | Field | Description |
| :--- | :--- | :--- | :--- |
| `0` | `4 B` | `Magic` | ASCII `"EPD1"` (`0x45 0x50 0x44 0x31`) |
| `4` | `1 B` | `Command` | `0x01` = Full Refresh, `0x02` = Partial Refresh, `0x03` = Clear White, `0x04` = Sleep, `0x05` = Ping |
| `5` | `1 B` | `Flags` | Bit 0: `1` = Auto-sleep after refresh (default `1`), Bits 1–7: reserved (`0`) |
| `6` | `2 B` | `X` (`uint16`) | Left coordinate (`0..1359`, must be multiple of `8`) |
| `8` | `2 B` | `Y` (`uint16`) | Top coordinate (`0..479`) |
| `10` | `2 B` | `W` (`uint16`) | Width in pixels (must be multiple of `8`; `1360` for Full Refresh) |
| `12` | `2 B` | `H` (`uint16`) | Height in pixels (`480` for Full Refresh) |
| `14` | `4 B` | `PayloadLen` (`uint32`) | Exact byte length of pixel data: `(W / 8) * H` (max `81600` bytes; `0` for Clear/Sleep/Ping) |
| `18` | `4 B` | `CRC32` (`uint32`) | IEEE 802.3 CRC32 of the `Payload` bytes (`0` if `PayloadLen == 0`) |
| `22` | `N B` | `Payload` | Raw 1-bit pixel bitmap, row-major, MSB-first (`1` = White, `0` = Black) |

### 3.2 Response Frame Format (ESP32 → Sender)

| Offset | Size | Field | Description |
| :--- | :--- | :--- | :--- |
| `0` | `4 B` | `Magic` | ASCII `"EPDR"` (`0x45 0x50 0x44 0x52`) |
| `4` | `1 B` | `Status` | `0x00` = OK, `0x01` = Bad Magic/Header, `0x02` = CRC Mismatch, `0x03` = Invalid Bounds (e.g., crosses `x=680` on partial or unaligned), `0x04` = EPD Busy Timeout |
| `5` | `3 B` | `Reserved` | `0x00 0x00 0x00` |

---

## 4. ESP32-S3 Thin-Client Firmware Specification

**Framework:** ESP-IDF v5.x (C/C++) or Rust (`esp-idf-svc`).  
**Memory Strategy:** Allocate a single static `81,600`-byte receive buffer in PSRAM (or internal SRAM) at boot. Zero dynamic heap allocations per frame.

### 4.1 Boot & Network Lifecycle
1. Initialize `SPI2_HOST` and W5500 Ethernet MAC/PHY.
2. Obtain IP via DHCP (with static DHCP lease per rack MAC address) or compiled-in static IP fallback.
3. Initialize `SPI3_HOST` and EPD control GPIOs (`PWR = LOW` at idle).
4. Start a single-client TCP listener on port `9100` with `SO_RCVTIMEO = 5s` and `TCP_NODELAY = 1`.
5. Enable Hardware Watchdog Timer (TWDT, 15 s timeout) so any wedged SPI or network state triggers an automatic clean reboot.

### 4.2 Command Execution Flow
1. Read exact 22-byte header. Validate `Magic == "EPD1"` and `PayloadLen <= 81600`.
2. For `Command == 0x02` (Partial Refresh):
   * Validate `X % 8 == 0` and `W % 8 == 0`.
   * Validate region does **not** cross the `x = 680` seam (`(X + W <= 680) || (X >= 680)`). If invalid, return `Status = 0x03`.
3. Read exact `PayloadLen` bytes into the static buffer and verify `CRC32`.
4. Drive the Waveshare 10.85" EPD:
   * **Full Refresh (`0x01`):** Wake panel (`PWR = HIGH`, hardware reset, init full LUT). Split each 170-byte scanline (`1360 / 8`) into:
     * Bytes `0..84` (`85 B`) → send to `CS_M` (Left controller).
     * Bytes `85..169` (`85 B`) → send to `CS_S` (Right controller).
     * Trigger full refresh sequence and wait on `BUSY` (timeout 10 s).
   * **Partial Refresh (`0x02`):** Wake panel (init partial LUT). Select `CS_M` if `X < 680` (using local `x = X`), or `CS_S` if `X >= 680` (using local `x = X - 680`). Set partial window `(local_x, Y, W, H)`, stream `Payload`, trigger partial refresh, and wait on `BUSY` (timeout 3 s).
   * **Auto-Sleep (`Flags & 0x01`):** Send EPD Deep Sleep command, then set `PWR = LOW`.
5. Send 8-byte `EPDR` response frame and wait for the next command (supports persistent TCP connection for batching multiple partial zones in one poll cycle).

---

## 5. x86_64 Go Sender Service Specification

**Target Platform:** `GOOS=linux GOARCH=amd64` (runs natively on Radxa X4 Intel N100 or HP MicroServer Gen8 Intel Xeon).  
**Dependencies:** Pure Go standard library + `golang.org/x/image/font` and `golang.org/x/image/font/opentype` (or pre-baked BDF/bitmap fonts). Compile with `CGO_ENABLED=0` for a single portable static binary.

### 5.1 Configuration (`config.yaml` or `config.json`)
```yaml
poll_interval: 30s
full_refresh_every_n_partials: 25
api_endpoint: "http://10.0.1.10:8080/api/v1/cluster/metrics"
api_timeout: 5s

racks:
  - name: "RACK 01"
    display_addr: "10.0.1.201:9100"
    nodes: ["gen8-01", "gen8-02", "radxa-01", "radxa-02"]
  - name: "RACK 02"
    display_addr: "10.0.1.202:9100"
    nodes: ["gen8-03", "gen8-04", "radxa-03", "radxa-04"]
```

### 5.2 Core Loop & Dirty-Zone Diffing
Maintain one `RackState` struct per configured rack, holding:
* `prevFrame [81600]byte` (last successfully acknowledged 1-bit framebuffer)
* `partialCount int` (resets to `0` on full refresh)
* `prevAlertActive map[string]bool` (tracks inverted alert zones to detect alert clearance)

On each `poll_interval` tick (per rack goroutine):
1. **Fetch Metrics:** HTTP GET from `api_endpoint`. If the API is unreachable, render an inverted `API UNREACHABLE` banner in the Global Footer Left zone without crashing.
2. **Render Full 1-Bit Canvas:** Draw the complete `1360 × 480` layout into an in-memory `currFrame [81600]byte` buffer (1-bit thresholded, no anti-aliasing) following `ui_design_guidelines.md`.
3. **Decide Refresh Mode:**
   * **Trigger Full Refresh (`0x01`)** if:
     * First run after service startup, OR
     * `partialCount >= full_refresh_every_n_partials`, OR
     * Any zone transitioned from an **inverted alert state** back to **normal white** (prevents dark ghosting).
   * **Otherwise, Diff Predefined Partial Zones:** Iterate over the 20 fixed byte-aligned safe zones (Header L/R, Footer L/R, and Zones A/B/C/D for each of the 4 columns). Extract the sub-rectangle bytes from `currFrame` and `prevFrame`; if they differ, queue a `0x02` Partial Refresh packet for that zone.
4. **Transmit Batch over TCP:**
   * Open (or reuse) TCP connection to `display_addr` with a 5 s dial/write deadline.
   * Send all queued packets sequentially. Set `Flags = 0x00` (stay awake) on intermediate partial zones in a batch, and `Flags = 0x01` (auto-sleep) on the **final** packet of the batch so the display wakes once, updates all dirty zones rapidly, and immediately sleeps.
   * Only update `prevFrame` and `partialCount` for zones that return `Status == 0x00`.
   * On connection failure, log the error and retry with exponential backoff on the next tick (do not block the other rack's goroutine).

### 5.3 Deployment (Systemd Unit)
Deploy as a minimal unprivileged `systemd` service on one Radxa X4 or Gen8 node:
* `MemoryMax=64M`, `CPUQuota=10%`
* `Restart=always`, `RestartSec=5`
* Optional: Run a second standby instance or host it in your existing K3s/Docker stack with `replicas: 1`.