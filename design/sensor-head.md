# Sensor-head PCB — AR0822 in 110-cartridge

## Doel
Kleine 4-layer PCB die in de filmholte van een 110-camera schuift; de AR0822-sensor zit exact
op het filmvlak (achter het 13×17 mm venster). Alles past binnen de cartridge-ruimte (~24 mm breed).

## Mechanisch
- Board outline: **18,0 × 22,0 mm**, dikte **0,8 mm** (4-layer)
- Sensor gecentreerd op het board; optische as = board-centrum
- Inbouwdiepte t.o.v. filmvlak: instelbaar in de 3D-geprinte houder (±0,5 mm)
- Connector J1 (Molex 0525592253, 22-pins 0,5 mm) aan de lange zijkant, FPC naar buiten

## Voeding (alle rails lokaal gegenereerd uit 3,3 V van de CSI-kabel)
| Rail | Waarde | Source | Opmerking |
|---|---|---|---|
| 3V3 | 3,3 V | pin 1/17 CSI | input, decoupling 10 µF + 100 nF |
| AVDD | 2,8 V | U2 AP2112K-2.8 | analog, extra 10 µF + 4× 100 nF dicht bij sensor |
| VDD_IO | 1,8 V | U3 AP2112K-1.8 | I/O, 1 µF + 100 nF |
| DVDD / VDD_MIPI | 1,05 V | U4 AP2112K-ADJ (R1=3,16k / R2=10,0k) | 1 µF + 100 nF per pin-groep |
| EXTCLK | 24 MHz | Y1 ABM8 + 2× 27 pF | direct naar sensor EXTCLK pin |

## AR0822 aansluitgroepen (PBGA75, 1,0 mm pitch)
- MIPI CSI-2: 4-lane data (D0±..D3±) + clock± → J1 pins volgens Pi 22-pin pinout
  (pin 2/3 CLK, 5/6 D0, 8/9 D1, 11/12 D2, 14/15 D3 — zie hardwarebook.info/Raspberry_Pi_CSI_Camera_22-pin)
- 2-draads serieel (SCCB/I2C): SCL/SDA → J1 (I2C pins, 3,3 V pull-up 2,2k op board)
- XCLK/EXTCLK: 24 MHz kristal
- XVS/HSYNC/PCLK: niet extern nodig (interne timing), wel 100nF-ontkoppeling
- PWDN/RESET: pull-up naar VDD_IO met 10k; host zet via I2C registers
- Alle GND-pinnen → solid ground plane (layer 2)

## Layoutregels
- 4-layer stack: L1 signalen / L2 GND / L3电源 (3V3, 2V8, 1V8, 1V05 planes) / L4 signalen
- MIPI-paren: 100 Ω differentieel, lengte-matched ±0,25 mm binnen het paar, kort (<15 mm)
- AVDD-plane direct onder de analoge pinnen; digitale en analoge massa's op één punt (ster-ground)
- Ontkoppelcondensatoren < 2 mm van de bijbehorende sensorpinnen
- Soldeer: reflow met stencil (PBGA 1,0 mm is hand-soldeerbaar met hot-air, maar stencil is betrouwbaarder)

## Aansluiting naar carrier
Via standaard 22-pins 0,5 mm FPC camera cable (bijv. Adafruit 1731 via DigiKey 6238161,
of officiele Pi camera cable 200/300 mm) naar de CSI-connector van de Pi Zero 2 W.
Let op: camera-kabel, geen display-kabel (andere pinout).
