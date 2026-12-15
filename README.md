# 110 Digital Back

Digitale back voor 110-filmcamera's als custom PCB in een 3D-geprinte cartridge-adapter.

## Varianten (KiCad project `kicad/`)
- **v6 — TRANSPORT BOARD, OVERSPECCED (board-v6.*, 22×40 mm)** ⭐ aanbevolen: AR0822 (MIPI, volle 8 MP)
  + **STM32N657X0H3Q** (M55 800 MHz, 4,2 MB SRAM, NPU, CSI raw 333 Mpix/s) + USB-C HS naar externe processor.
  Crop **2,4×**. Voeding via USB-C VBUS.
- v5 (board-v5.*, 22×32 mm): AR0822 + ESP32-P4 + USB-C (P4 ISP cap 1080p).
- v4: AR0822 + ESP32-P4 + ESP32-C6 WiFi in-camera. v3: OV5640 + ESP32-S3 (crop 4,7×).

## Bestanden
- `kicad/` — KiCad 8/9 project met alle boards (v6 eerst in pro-lijst)
- `BOM.csv` — per variant DigiKey-geverifyerde parts (v6: STM32N657X0H3Q = DigiKey 25675974, in stock)
- `design/board-v6.md` etc. — layout, rails, software

## Open punten
- AR0822 init-registers via I2C; MIPI 100Ω differentieel routen; VFBGA reflow
- HSE 40 MHz verifiëren in RM0486; IR-cut filter op sensor
