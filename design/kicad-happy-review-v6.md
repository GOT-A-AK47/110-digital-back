# kicad-happy review — board-v6 (local run)

Tool: [aklofas/kicad-happy](https://github.com/aklofas/kicad-happy) v3.0.2, scripts run
directly (`skills/kicad/scripts/analyze_schematic.py` / `analyze_pcb.py`, pure Python, no deps).
The same review also runs automatically on every PR via `.github/workflows/kicad-review.yml`.

Commands:

```bash
python3 analyze_schematic.py kicad/board-v6.kicad_sch --compact -o /tmp/v6_sch.json
python3 analyze_pcb.py kicad/board-v6.kicad_pcb --compact --schematic /tmp/v6_sch.json -o /tmp/v6_pcb.json
```

Both parse **without errors** (rc=0) — independent confirmation that the generated
KiCad 8-format files are valid and loadable.

## Schematic (board-v6): 25 components, 98 nets, 126 findings (3 error / 51 warn / 72 info)

Errors:
- **DS-001** no `datasheets/` dir and 0% MPN coverage *in schematic fields* — MPNs live in
  `BOM.csv`; to enable datasheet-backed verification, add MPN properties in the schematic
  or sync datasheets into `datasheets/`.
- **LR-001** LED D1 has no series current-limiting resistor — **real issue, fix: add ~330R–1k
  in series with D1**.
- **SS-001** sourcing gate: 0/16 unique parts carry an MPN field in the schematic (see BOM.csv).

Warnings worth acting on:
- Many `single-pin nets` on U1/J1 — artifact of the simplified lib symbols (generic pin names
  vs. label names); connectivity itself is complete (0 unconnected pins).

## PCB (board-v6): 16 findings (6 error / 9 warn / 1 info)

Errors — all courtyard overlaps caused by oversized `fp_rect` in the generated footprints
(easy fix: shrink courtyard rectangles or move parts):
- J1↔U5 (2.34 mm²), J1↔U6 (2.70 mm²), U2↔SW1 (7.0 mm²), U2↔U3 (13.52 mm²),
  U2↔Y1 (3.25 mm²), U2↔Y2 (5.85 mm²)

Warnings:
- 0 fiducials on F.Cu (add ≥3 for assembly)
- 0% test-point coverage (15 signal nets)
- minor courtyard overlaps U1↔C1..C3, U2↔D1/R1, J1↔U7, U7↔RccCC1

## Next steps
1. Add series resistor for D1, shrink courtyard rects, add fiducials/test points.
2. Populate MPN fields in the schematic (from BOM.csv) so DS-001/SS-001 clear and the
   digikey/datasheets skills can verify pinouts.
3. Re-run analyzers; compare with `diff_analysis.py` for regression tracking.
