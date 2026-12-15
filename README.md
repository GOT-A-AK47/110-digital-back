# 110 Digital Back

Digitale back voor 110-filmcamera's als custom PCB in een 3D-geprinte cartridge-adapter.

## Varianten (KiCad project `kicad/`)
- **v5 — TRANSPORT BOARD (board-v5.*, 22×32 mm)** ⭐ aanbevolen: AR0822 MIPI-sensor + ESP32-P4
  als MIPI→USB bridge; één USB-C kabel naar externe processor (Pi Zero 2 W / PC / gsm).
  Crop **2,4×**, volle 8 MP. Voeding via USB-C (geen accu in camera).
- v4 (board-v4.*, 22×44 mm): AR0822 + ESP32-P4 + ESP32-C6 WiFi in-camera (P4 ISP cap 1080p).
- v3 (board.*, 22×42 mm): OV5640 DVP + ESP32-S3-WROOM, WiFi direct naar gsm (crop 4,7×).

## Bestanden
- `kicad/` — KiCad 8/9 project met alle 3 boards
- `BOM.csv` — per variant DigiKey-geverifyerde parts
- `design/board-v5.md` (en board.md / board-v4.md) — layout, rails, software

## Open punten
- AR0822 driver op ESP32-P4 (esp_cam_sensor) porten/verifiëren
- AR0822 PBGA75 reflow; ball-map uit onsemi datasheet; IR-cut filter
- USB-C CC pulldowns 5,1k; MIPI 100Ω differentieel route-n
