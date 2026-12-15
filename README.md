# 110 Digital Back

Digitale back voor 110-filmcamera's als custom PCB in een 3D-geprinte cartridge-adapter.

## Varianten
- **v4 (board-v4.*, 22×44 mm)**: AR0822 MIPI-sensor + ESP32-P4 (MIPI CSI-2) + ESP32-C6 (WiFi naar gsm).
  Crop 2,4× op papier, MAAR ESP32-P4 ISP cap = 1920×1080 → effectief ≈4,8× (zie design/board-v4.md).
- **v3 (board.*, 22×42 mm)**: OV5640 DVP + ESP32-S3-WROOM — 5 MP, crop 4,7×, simpelste software.
- **Optie C (fallback voor volle 8 MP / 2,4×)**: AR0822 + Pi Zero 2 W als externe wireless box.

## Bestanden
- `kicad/` — KiCad 8/9 project (v3 + v4 boards)
- `BOM.csv` — DigiKey-geverifyerde parts per variant
- `design/board.md`, `design/board-v4.md` — layout, rails, software, GPIO

## Open punten
- AR0822 driver op ESP32-P4 checken (esp_cam_sensor registry); anders optie C
- AR0822 PBGA75 reflow; ball-map uit onsemi datasheet
- ESP32-P4 bare SoC + extern flash; C6 antenne-zone vrijhouden
