# 110 Digital Back v3 — single DIY PCB

Universele digitale back voor 110-filmcamera's als **één custom PCB (22 × 42 mm, 0,8 mm)**
die in een 3D-geprinte 110-cartridge-adapter past. De **kale OV5640-sensor** wordt direct op
de PCB gesoldeerd en staat op het filmvlak; de **ESP32-S3-WROOM-1-N8R8** (WiFi + 8 MB PSRAM)
regelt alles: foto's via sluiterknop naar microSD.

## Waarom deze architectuur
- MIPI-sensoren (AR0822/IMX477) hebben een Linux-board nodig (Pi Zero 2 W = te groot) → daarom
  DVP-parallel sensor OV5640 + ESP32-S3, alles op één klein board.
- Cropfactor OV5640 t.o.v. 110-film (13×17 mm): **≈ 4,7×**, 5 MP.

## Bestanden
- `kicad/110-digital-back.kicad_pro` — KiCad 8/9 project
- `kicad/board.kicad_sch` — schema (OV5640 + ESP32-S3-WROOM + 4 LDO's + lader + SD + knop)
- `kicad/board.kicad_pcb` — PCB 22×42 mm: sensor bovenaan (filmvlak), module midden, power onder
- `BOM.csv` — alle parts met DigiKey artikelnummers (geverifieerd)
- `design/board.md` — layout, rails, GPIO-mapping, software

## Open punten
- OV5640 kale chip is bij DigiKey discontinued; bron via LCSC/AliExpress, óf DigiKey-fallback
  Camemake CM_DVP_OV5640_UNIVERSAL (27545815, lens eraf schroeven)
- CLCC-48 reflow-solderen; IR-cut filter lijmen; antenne-zone vrijhouden
- Routing in KiCad afmaken (DRC draaien) vóór bestellen
