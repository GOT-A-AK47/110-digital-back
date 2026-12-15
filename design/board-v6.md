# v6 — Transport board OVERSPECCED (22 × 40 mm, 0,8 mm)

Topvariant: **STM32N657X0H3Q** (i.p.v. ESP32-P4).

```
[110 camera]  AR0822 ──MIPI CSI-2 2-lane──► STM32N657X0H3Q ──USB 2.0 HS (OTG+UCPD)──► USB-C ──► externe processor
               (filmvlak, top)   VFBGA264 14x14mm, M55 800MHz, 4.2MB SRAM, NPU 600 GOPS, ISP, H264
```

## Waarom dit de "overspec" is
- MIPI CSI-2 v1.3, 2 lanes × 2,5 Gbps → **raw tot 333 Mpix/s**: de AR0822 kan op **volle 3840×2160 (8 MP)** worden uitgelezen (geen 1080p-cap zoals de P4)
- Eigen ISP (5 MP@30 fps) + H264-encoder + Neural-ART NPU (600 GOPS)
- USB HS OTG met UCPD → direct USB-C naar externe processor; voeding 5 V via VBUS
- 4,2 MB contiguous SRAM on-chip; flash extern via XSPI (W25Q128JV 16 MB)

## Layout (board-v6.kicad_pcb)
- Top (y≈6): AR0822 (14×9,5) — filmvlak, crop 2,4×
- Midden (y≈21): STM32N657X0 (14×14), flash, 40 MHz HSE
- Onder: LDO-rails 5V→3V3→2V8/1V8/1V05, USB-C (onder), knop, LED, CC 5,1k

## Software
- STM32CubeIDE / STM32CubeMX, HAL DCMI-MIPI (CSI-2); AR0822 register init via I2C
- USB: custom bulk of UVC naar externe host; sluiter via GPIO of USB-command
- Dev-kit ter referentie: STM32N6570-DK (DigiKey 25724059) / NUCLEO-N657X0-Q (25724056)

## Let op
- VFBGA264 14×14, 0,8 mm pitch → reflow met stencil verplicht; ball-map uit RM0486/datasheet
- HSE 40 MHz: check reference design (RM0486); MIPI-paren 100 Ω differentieel
- N6 heeft géén WiFi — dat doet de externe processor (of voeg ESP32-C6 toe als je in-camera WiFi wilt)

- U1 AR0822 footprint now uses the REAL mPBGA75 ball map from the onsemi datasheet (Fig.5/Table 4): 12 cols x 8 rows, pads named by ball id (EXTCLK=G6, RESET_N=H6, SCL=C11, SDA=C12, CLKP=B5, CLKN=A5, DATA0=B7/A7, DATA1=B6/A6, ...), 58 pads netted. Schematic symbol pins = ball ids (stacked power pins). Pitch assumed 1.0mm - verify against package drawing before fab.

- U2 STM32N657X0H3Q footprint = real VFBGA264 B0GH: 14x14x1mm, 0.8mm pitch, 17 cols x 16 rows, 264 balls (8 depop), pads named by ball id; symbol pins = ball ids. Ball ASSIGNMENT of our signals is provisional (edge balls) - verify vs ST datasheet Fig.12/13 ballout before fab. AR0822 ball map is exact (datasheet Fig.5/Table 4), pitch 1.00mm confirmed (PBGA-75 14.00x9.50x1.55, 1.00P).
