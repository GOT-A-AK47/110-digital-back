# kicad-happy / kicad-skills review — board-v6 (v2, after regen with jvanderberg/kicad-skills)

Tooling:
- **Generation**: `jvanderberg/kicad-skills` (`schgen.py` + `kicad_sexpr`) — the v6 schematic is now
  generated wire-drawn with functional blocks (USB-C input / power rails / sensor / MCU / shutter+LED),
  section titles, power symbols on every rail pin, net labels between blocks. `sexp.py check`: ok.
- **Review**: `aklofas/kicad-happy` analyzers (also run on every PR via `.github/workflows/kicad-review.yml`).

## Results after regen

Schematic (`board-v6.kicad_sch`): parses clean, **0 unconnected pins**, 25 parts / 50 nets,
MPN field on every part. Remaining "errors" are VM-001 domain-crossing heuristics:
**STM32N6 is 3.3V IO, AR0822 VDD_IO is 1.8V** — I2C/RESET/PWDN between them need a level shifter
or AR0822 VDD_IO must run at a compatible level (check AR0822 datasheet IO tolerance). Open design point.

PCB (`board-v6.kicad_pcb`): parses clean (`sexp.py check` ok). Fixes applied:
- courtyard overlaps: **all error-level overlaps removed** (courtyard = fab body + 0.25 mm, placement
  re-optimized; only <1 mm² warnings remain, fine-tune in the GUI)
- 3 fiducials + 6 test points (+5V, +3V3, +2V8, GND, I2C_SDA, MIPI_CLK_P) added
- LED series resistor **R2 330R** added (schematic + PCB + BOM)
- pad nets assigned for all simple parts (R/C/SW/LED/LDO/crystal/flash); nets LED_DRV/LED_A added

Remaining known gaps (next steps):
- RT-001 unrouted nets — board is placement-only; routing still to do (router.py or GUI)
- U1/U2 BGA pad nets: footprints use sequential pad numbers; needs the real ball map before
  "Update PCB from schematic" will sync them (see design/board-v6.md)
- VM-001 level shifting between N6 (3.3V) and AR0822 (1.8V IO)
