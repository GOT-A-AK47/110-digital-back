# v4 — AR0822 (MIPI) + ESP32-P4 + ESP32-C6, single board 22 × 44 mm

Board past in een 3D-geprinte 110-cartridge-adapter (cartridge ≈ 24 × 15,5 × 46 mm).

## Blokdiagram
```
AR0822 (filmvlak, bovenkant board)
  │ MIPI CSI-2 (2-lane + CLK) + I2C + 24 MHz XCLK
  ▼
ESP32-P4NRW16X (QFN104 10×10, 16 MB PSRAM in package, extern 16 MB flash W25Q128JV)
  │ UART of SDIO
  ▼
ESP32-C6-WROOM-1-N8 (WiFi 6 / BLE) ──► JPEG over WiFi naar telefoon
  + microSD backup, sluiterknop, LiPo + MCP73831 lader, LDO rails 3V3/2V8/1V8/1V05
```

## Layout (board-v4.kicad_pcb)
- Top (y≈6,5 mm): **AR0822** (14×9,5 mm) — sensor center = filmvlak
- Midden: **ESP32-P4** (10×10), flash, 40 MHz kristal
- Onder: **ESP32-C6-WROOM-1** (16,6×13,2 mm, antenne bovenaan vrijhouden!), microSD, knop, LDO's, lader, JST

## ⚠️ Belangrijke beperking (geverifieerd in Espressif docs)
De **ESP32-P4 ISP accepteert max 1920×1080 input** (esp_cam_sensor, Note 1). De AR0822 op
volle 4K gaat dus niet; in de praktijk capture je 1080p-window → **effectieve crop ≈ 4,8×**.
Voor de volle 8 MP / crop 2,4× heb je een Linux-host nodig (Pi Zero 2 W, optie C).

## Software
- ESP-IDF + `esp_cam_sensor` (P4, MIPI-CSI); AR0822-driver: check registry/community port
  (AR0521-achtig); zoniet zelf driver op basis van onsemi register set
- P4 → C6: UART (JPEG chunks) of SDIO; C6 draait WiFi AP/STA en pusht naar telefoon (HTTP/MQTT)
- Foto trigger: sluiterknop op GPIO SHUTTER

## Rails
3V3 (P4/C6/SD), 2V8 AVDD, 1V8 DOVDD/VDD_IO, 1V05 DVDD/VDD_MIPI — alle uit VBAT via AP2112K.
