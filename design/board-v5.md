# v5 — Transport board (22 × 32 mm, 0,8 mm, 4-layer)

In de 110-camera: **alleen dit board**. Data + power gaan via één USB-C kabel naar de
externe processor (Pi Zero 2 W box, PC of telefoon met USB-host).

```
[110 camera]  AR0822 ──MIPI 2-lane──► ESP32-P4NRW16X ──USB 2.0 HS (OTG)──► USB-C ──► [externe processor]
              (filmvlak, bovenkant)   (QFN104 10x10, 16MB PSRAM)            (VBUS 5V power IN)
```

## Layout (board-v5.kicad_pcb)
- Top (y≈6 mm): **AR0822** — sensor center = filmvlak (crop **2,4×**, volle 8 MP door extern te verwerken)
- Midden: **ESP32-P4** + 16 MB flash W25Q128JV + 40 MHz kristal + 24 MHz kristal
- Onder: LDO-rails (5V→3V3→2V8/1V8/1V05), **USB-C GCT USB4085** (onderkant), knop, LED, CC-pulldowns 5,1k

## Voeding
Geen accu in de camera: **5 V komt via USB-C VBUS** van de externe processor.

## Software
- ESP-IDF, `esp_cam_sensor` MIPI-CSI op P4; AR0822 driver porten/aanmaken (onsemi register set)
- USB: UVC of custom bulk stream naar externe host; sluiter via knop (GPIO) of via USB-command
- Externe processor (bijv. Pi Zero 2 W): ontvangt frames, slaat JPEG/RAW op, WiFi naar gsm

## Let op
- P4 ISP cap 1920×1080 geldt ALLEEN bij interne ISP-pipeline; bij USB-streaming naar extern
  kun je (afhankelijk van driver) hogere resolutiesíf doorsturen — verifiëren in praktijk
- AR0822 PBGA75 reflow; ball-map uit onsemi datasheet; IR-cut filter lijmen
