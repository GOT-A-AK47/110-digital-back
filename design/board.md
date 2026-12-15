# v3 — Single DIY board (22 × 42 mm, 0,8 mm, 4-layer)

Eén PCB met álles erop: kale OV5640-sensor gesoldeerd op het filmvlak + ESP32-S3-WROOM-1-N8R8
+ microSD + LiPo-lader + 4 LDO's + sluiterknop. Past in een 3D-geprinte 110-cartridge-adapter
(cartridge ≈ 24 × 15,5 × 46 mm).

## Layout (board.kicad_pcb)
- **Bovenkant (y≈6 mm): OV5640 CLCC-48 (7×7 mm)** — sensor center = filmvlak; de 3D-adapter
  positioneert deze kant exact in het filmvenster (13×17 mm)
- **Midden: ESP32-S3-WROOM-1-N8R8 module** (18×25,5 mm, eigen antenne — hou antenne-zone vrij)
- **Onderkant: LDO's (3V3/2V8/1V8/1V2), MCP73831, microSD, knop, LED, JST LiPo**
- 2 montagegaten (Ø2,2 mm) in de hoeken

## Sensor rails (uit 3,3 V of VBAT)
| Rail | LDO | Opmerking |
|---|---|---|
| +3V3 | U3 AP2112K-3.3 | MCU, SD, sensor DOVDD via eigen rail |
| +2V8 | U4 AP2112K-2.8 | OV5640 AVDD |
| +1V8 | U5 AP2112K-1.8 | OV5640 DOVDD |
| +1V2 | U6 AP2112K-1.2 | OV5640 DVDD (core) |
| XCLK | Y1 24 MHz | 2× 27 pF load caps |

## Camera GPIO mapping (esp32-camera, voorbeeld voor WROOM op custom board)
```
XCLK=15 SIOD=4 SIOC=5 D7=16 D6=17 D5=18 D4=12 D3=10 D2=8 D1=9 D0=11
VSYNC=6 HREF=7 PCLK=13 PWDN=-1 RESET=-1
```
(aanpasbaar in code; SD op SD_CMD/CLK/D0-D3 GPIOs van de module-pins).

## Software
- Arduino-ESP32 `esp32-camera` library, board "ESP32S3 Dev Module", PSRAM enabled
- Foto bij knopdruk (GPIO SHUTTER) → JPEG naar microSD; desnoods WiFi upload
- Crop t.o.v. 110-film: ≈ 4,7× (OV5640 actief vlak 3,67 × 2,76 mm)

## Let op
- OV5640 kale chip: reflow (CLCC) — of DigiKey-fallback Camemake DVP-module (lens eraf)
- IR-cut filter glaasje over de sensor lijmen
- Antenne-zone van de WROOM vrijhouden (keep-out)
