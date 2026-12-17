# fleet-eyes

e-paper status displays for the two racks. One Go sender on a rack node reads
monitoring data, draws the image and pushes it to an ESP32-S3 on each rack,
which only shows it. There is no code yet: the specification is
[docs/Implementation_specs.md](docs/Implementation_specs.md) and the layout is
[docs/ui_design_guidelines.md](docs/ui_design_guidelines.md), with a
[mockup](docs/mockup.jpeg).

## Boundaries

- Show monitoring data; change nothing on any host.
- The data source is meant to be Fleet Watch. Its
  [API contract](https://github.com/alibotean/fleet-watch/blob/main/docs/api.md)
  belongs to that project: ask for changes there, do not work around them here.
- Show missing or old data as such. Never fill in values or use demo data when
  the source fails.
- Keep credentials, private keys and internal captures out of Git.
- Flashing hardware, deploying the sender and changing the network need the
  operator's authorization.

## Work

Commit small, tested steps with one goal each. Check `git status` first and keep
others' uncommitted work. Push only when the operator asks. When code exists,
`go test ./...` passes before a commit; say what was not tried on real hardware.

## Open mismatches with Fleet Watch

Settle these before writing the sender:

- **Address:** the specification polls `/api/v1/cluster/metrics` on a
  placeholder address. That path does not exist, and Fleet Watch has no
  read-only credential for a display yet.
- **Limits:** the layout warns at CPU 75 °C and drive 48 °C, critical at 85 °C.
  Fleet Watch uses warning/critical 80/90 °C for CPUs, 45/55 °C for hard disks
  and 60/70 °C for SSDs. The display should show Fleet Watch's verdict, not
  judge again.
- **Data:** the layout shows network rates, uptime, ZFS pools, virtual machines
  and pods. Fleet Watch collects none of these, and Fleet storage is md RAID.
- **Names:** `gen8-01`, `radxa-01` and the like are placeholders.
