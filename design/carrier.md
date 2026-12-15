# Carrier board — host, power, bediening

Plaats: in de lege holte van de 110-body (waar normaal de opneemspoel zit) of in een
3D-geprinte achterwand.

## Blok
- LiPo 3,7 V (502030/402035, met protectie) → J11 (JST-PH)
- MCP73831T-2ACI/OT (U11) laadt de LiPo via 5 V op J10 (micro-USB), PROG=2,2 kΩ → 500 mA
- TPS61099DRVR (U12) boost VBAT → 5,0 V (Rfb: 5,0 V = Vref 0,6 V → top 75k / bottom 10k,
  controleer datasheet), L1 = 1 µH/1,5 A 0402 → voedt Pi Zero 2 W via GPIO 5V-pinnen of micro-USB
- Pi Zero 2 W (SC0510): CSI 22-pins ← FPC-kabel ← sensor-head J1
- Sluiterknop SW1 op GPIO (bijv. GPIO26) + GND; status-LED D1 op GPIO (bijv. GPIO27)
- microSD in de Pi voor opslag van foto's (libcamera: `libcamera-jpeg`)

## Software (Pi)
- Raspberry Pi OS Bookworm, libcamera
- `libcamera-jpeg -o foto.jpg` bij knopdruk (GPIO event), of python picamera2
- AR0822-ondersteuning: check `libcamera` supported sensors; zoniet: device-tree overlay
  op basis van een vergelijkbare onsemi-sensor (AR0521) — dit is het grootste softwarerisico

## Bedradingsoverzicht
- Sensor-head J1 (22-pins FPC) → Pi Zero 2 W CSI (22-pins FPC), 200–300 mm kabel
- Carrier 5 V → Pi Zero 2 W (GPIO pin 2/4 = 5V, pin 6 = GND)
- LiPo → lader → boost → 5 V
