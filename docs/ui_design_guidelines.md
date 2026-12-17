# UI Design Guidelines: 10.85" 1-Bit e-Paper Rack Telemetry Dashboard

**Target Hardware:** Waveshare 10.85-inch Black & White e-Paper HAT+ (SKU `29790`)  
**Target Environment:** Two 19-inch wall-mounted home lab racks, each housing **2× HP MicroServer Gen8** and **2× Radxa X4** nodes.  
**Audience:** Designers and frontend/graphics engineers implementing the dashboard renderer with no prior context.

---

## 1. Hardware Constraints & Rendering Rules

Before designing or rendering any element, the executor **must** adhere to these physical display constraints:

1. **Resolution & Aspect Ratio:** `1360 × 480` pixels (`259.76 × 91.68 mm` active area, ~133 PPI).
2. **Strict 1-Bit Color Depth:** Every pixel is either **pure black (`0`)** or **pure white (`1` / `255`)**. There are **no native grayscale levels**.
   * **No anti-aliasing:** Disable font smoothing and anti-aliasing completely. Anti-aliased edges dither into speckled dots on 1-bit panels, reducing legibility and increasing ghosting.
   * **No drop shadows, gradients, or alpha transparency.**
   * **Avoid dithering/stippling** for backgrounds; rely on whitespace, crisp `1–2 px` lines, and solid black inverted blocks for visual hierarchy.
3. **Dual-Controller Hardware Seam (`x = 680`):** Internally, the panel is split into two `680 × 480` halves:
   * **Left Controller (`CS_M`):** `x = 0` to `x = 679`
   * **Right Controller (`CS_S`):** `x = 680` to `x = 1359`
   * **CRITICAL RULE:** No partial-refresh bounding box may cross `x = 680`. Any full-width element (such as the Global Header or Global Footer) must be split into two independent update regions: one on the left (`x < 680`) and one on the right (`x >= 680`).
4. **8-Pixel Horizontal Byte Alignment:** The framebuffer packs 8 horizontal pixels per byte (MSB first).
   * **CRITICAL RULE:** Every partial-refresh region's `x0` (left edge) and `width` **must be exact multiples of 8**.
   * Leave at least `4–8 px` of white padding between any partial-refresh bounding box and adjacent static grid lines so partial updates never clip static borders.
5. **Passive Reflective Surface:** The display has no backlight. Design for **~85% white background / ~15% black ink** in normal operation to maximize ambient light reflection and readability from 2–3 meters away.

---

## 2. Master Layout Grid (`1360 × 480`)

The layout is divided into a **Global Header**, **four equal `340 px` Node Columns**, and a **Global Footer**.

* **Static Structural Lines (drawn only during Full Refresh):**
  * Header bottom rule: `3 px` solid black line at `y = 53..55` (`x = 0..1359`).
  * Footer top rule: `2 px` solid black line at `y = 440..441` (`x = 0..1359`).
  * Center spine (masks the `x = 680` controller seam and separates server classes): `4 px` solid black vertical line at `x = 678..681` (`y = 56..439`).
  * Inner column dividers: `2 px` solid black vertical lines at `x = 339..340` and `x = 1019..1020` (`y = 56..439`).

### 2.1 Horizontal Column & Safe-Zone Coordinates

Each column has an identical **`312 px` (39 bytes)** horizontal partial-refresh safe zone.

| Column | Assigned Node | Full Column `X` | Safe Partial-Refresh `X` (`x0..x1`) | Safe Width | Controller |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Col 1** | `GEN8-01` | `0..339` | `16..328` | `312 px` (39 B) | Left (`CS_M`) |
| **Col 2** | `GEN8-02` | `340..679` | `352..664` | `312 px` (39 B) | Left (`CS_M`) |
| **Col 3** | `RADXA-01` | `680..1019` | `696..1008` | `312 px` (39 B) | Right (`CS_S`) |
| **Col 4** | `RADXA-02` | `1020..1359` | `1032..1344` | `312 px` (39 B) | Right (`CS_S`) |

### 2.2 Vertical Bands & Per-Column Zones

| Band / Zone | Full `Y` Range | Safe Partial `Y` (`y0..y1`) | Safe Height | Refresh Cadence |
| :--- | :--- | :--- | :--- | :--- |
| **Global Header (L/R)** | `0..55` | `8..48` | `40 px` | On sync / quorum change |
| **Zone A: Node Banner** | `56..103` | `60..100` | `40 px` | On state/alert change |
| **Zone B: CPU & RAM** | `104..215` | `112..208` | `96 px` | High (every 30–60 s) |
| **Zone C: Temp & Net** | `216..311` | `224..304` | `80 px` | Medium (every 30–60 s) |
| **Zone D: Platform Strip** | `312..439` | `320..432` | `112 px` | Low (every 2–5 min or event) |
| **Global Footer (L/R)** | `440..479` | `448..472` | `24 px` | On sync / alert change |

---

## 3. Zone-by-Zone Component Specifications

### 3.1 Global Header (`y = 8..48`)
* **Left Region (`x = 16..664`, `w = 648 px`):**
  * Left-aligned: Rack identifier (`RACK 01 // CLUSTER`, `24 px` bold sans-serif).
  * Right-aligned inside left region: Quorum badge (`4/4 UP` in a `1 px` outlined pill; inverts to solid black with white text if any node is down).
* **Right Region (`x = 696..1344`, `w = 648 px`):**
  * Left-aligned: Aggregate cluster load or power draw (`LOAD 4.12 · 148W`, `18 px` bold monospace).
  * Right-aligned: Last sync timestamp (`SYNC 14:32:10`, `18 px` regular monospace).

### 3.2 Zone A — Node Banner (`y = 60..100`, `312 × 40 px`)
* **Normal State:** White background, black text.
  * Left: Hostname (`GEN8-01`, `22 px` bold sans-serif) + small role/IP tag underneath or inline (`10.0.1.11`, `12 px` monospace).
  * Right: Status pill (`OK`, `14 px` bold monospace inside a `1 px` black rounded/square border).
* **Critical State:** Entire `312 × 40 px` rectangle fills with **solid black**; hostname and status (`DEGRADED` or `OFFLINE`) render in **pure white**.

### 3.3 Zone B — CPU & RAM (`y = 112..208`, `312 × 96 px`)
Split horizontally into two equal `152 × 96 px` blocks with an `8 px` center gutter:
* **Left Block (CPU):**
  * Micro-label (`CPU`, `12 px` bold sans-serif, top-left).
  * Hero value (`42%`, `36 px` bold tabular monospace).
  * Sub-metric (`L 1.84`, `13 px` monospace).
  * **10-Segment Bar** at the bottom of the block: 10 discrete `12 × 8 px` rectangles with `3 px` horizontal gaps. Active segments are solid black; inactive segments are `1 px` black outlines with white fill.
* **Right Block (RAM):**
  * Micro-label (`RAM`, `12 px` bold sans-serif).
  * Hero value (`68%`, `36 px` bold tabular monospace).
  * Sub-metric (`10.9/16G`, `13 px` monospace).
  * **10-Segment Bar** identical to CPU.

### 3.4 Zone C — Thermal & Network (`y = 224..304`, `312 × 80 px`)
Split horizontally into two `152 × 80 px` blocks with an `8 px` gutter:
* **Left Block (Thermals):**
  * Micro-label (`TEMP`, `12 px` bold sans-serif).
  * Primary value (`54°C`, `28 px` bold tabular monospace).
  * Secondary sensor (`FAN 22%` on MicroServer Gen8; `NVME 41°C` on Radxa X4, `13 px` monospace).
* **Right Block (Network I/O):**
  * Micro-label (`NET`, `12 px` bold sans-serif).
  * Download rate (`↓ 142M`, `20 px` bold tabular monospace).
  * Upload rate (`↑  38M`, `20 px` bold tabular monospace).

### 3.5 Zone D — Platform-Specific Hardware Strip (`y = 320..432`, `312 × 112 px`)

#### Variant 1: HP MicroServer Gen8 (Columns 1 & 2)
* **Top Half (`y = 320..374`, `54 px` tall):** Four `72 × 50 px` drive bay tiles (`B1`, `B2`, `B3`, `B4`) with `8 px` gaps.
  * Each tile displays: Bay ID (`B1`, `12 px` bold), SMART status (`OK`, `WARN`, `FAIL`, `14 px` bold), and drive temp (`34°`, `13 px` monospace).
  * Healthy bays: `1 px` black border, white fill, black text.
  * Warning/Failed/Missing bays: **Solid black fill, white text**.
* **Bottom Half (`y = 382..432`, `50 px` tall):**
  * Storage pool bar + label (`ZFS 64% · 11.2/18T`, `14 px` bold monospace).
  * Bottom uptime/workload line (`UP 48d · 6 VM · 9 CT`, `13 px` monospace).

#### Variant 2: Radxa X4 (Columns 3 & 4)
* **Top Half (`y = 320..374`, `54 px` tall):** Two `152 × 50 px` tiles with an `8 px` gap.
  * Left tile: NVMe health (`NVME 41%` / `2% WEAR`, `14 px` bold + `12 px` regular).
  * Right tile: NIC & orchestration (`2.5G LINK` / `14 PODS`, `14 px` bold + `12 px` regular).
* **Bottom Half (`y = 382..432`, `50 px` tall):**
  * **30-Minute CPU Sparkline** (`312 × 24 px`): 30 discrete `8 × 24 px` vertical bar slots (`2 px` gaps) representing 1-minute CPU load averages, drawn as solid black stepped bars from the baseline.
  * Bottom uptime/workload line (`UP 48d · K3S READY`, `13 px` monospace).

### 3.6 Global Footer (`y = 448..472`)
* **Left Region (`x = 16..664`, `w = 648 px`):** Active alert ticker (`0 ACTIVE ALERTS` in normal state; **solid black banner with white text** when `>= 1` alert is active, e.g., `ALERT: GEN8-02 BAY 3 TEMP 51°C`).
* **Right Region (`x = 696..1344`, `w = 648 px`):** Right-aligned telemetry diagnostics (`API 200 · PARTIAL 14/30 · FULL IN 8m`, `14 px` monospace).

---

## 4. Typography & Iconography

* **Primary UI / Headers:** Geometric or humanist bold sans-serif with open counters (**Inter Bold** or **Barlow Condensed Bold**). Minimum size: `12 px`.
* **Live Metrics / Numbers:** Strict **tabular monospace** (**JetBrains Mono Bold** or **IBM Plex Mono Bold**). Fixed-width digits prevent horizontal jitter during partial refreshes when values change (e.g., `11%` → `88%`).
* **Icons:** Use simple 1-bit pixel-aligned glyphs (`↓`, `↑`, `°`) or `1–2 px` geometric primitives. Never scale down complex SVG icons below `16 × 16 px`.

---

## 5. Alert Hierarchy & Refresh Hygiene

Because color is absent, **ink inversion** is the primary visual signal:

| Severity | Trigger Condition | Visual Treatment | Refresh Action |
| :--- | :--- | :--- | :--- |
| **Normal** | All metrics nominal | White canvas, `1 px` outlined badges | `0.6 s` partial refresh on changed zones only |
| **Warning** | CPU temp `>= 75°C`, RAM `>= 90%`, Drive `>= 48°C` | Invert **only the affected metric block or drive bay tile** (solid black fill, white text) | `0.6 s` partial refresh on that zone |
| **Critical** | Node offline, ZFS degraded, fan fail, temp `>= 85°C` | Invert entire **Zone A Node Banner** + **Global Footer Left** | Immediate `0.6 s` partial refresh |
| **Cleared** | Any inverted black block returns to normal white | Restore white background | **Force 1 Full Refresh (`3.5 s`)** to eliminate dark ghosting |

### Anti-Ghosting & Panel Longevity Rules
1. **Dirty-Zone Diffing:** Never issue a partial refresh for a zone whose rendered pixel bytes are identical to the previous frame.
2. **Scheduled Full Wipe:** Execute a **`3.5 s` Full Refresh** after every **20–30 partial refresh cycles** (roughly every 15–30 minutes).
3. **Mandatory Deep Sleep:** Immediately after every full or partial refresh completes, place the e-Paper controller into deep sleep mode to prevent permanent panel degradation from sustained drive voltage.