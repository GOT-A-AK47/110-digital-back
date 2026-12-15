# 110 Digital Back — AR0822 custom sensor board

Universele digitale back voor 110-filmcamera's: kale onsemi AR0822 sensor (1/1.8", 8,3 MP,
3840×2160) op een eigen mini-PCB die op het filmvlak (13×17 mm venster) in de 110-filmholte
past, via een 22-pins MIPI FPC-kabel verbonden met een Raspberry Pi Zero 2 W elders in de body.

## Kernspecificaties
- Sensor: onsemi AR0822 (PBGA75, 14,0 × 9,5 × 1,55 mm), 2,0 µm BSI, 4K30
- Cropfactor t.o.v. 110-film (13×17 mm, diagonaal 21,4 mm): **≈ 2,4×**
- Host: Raspberry Pi Zero 2 W (MIPI CSI-2, 22-pins 0,5 mm)
- Voeding: 3,7 V LiPo → lader (MCP73831) → boost 5 V (TPS61099) voor de Pi;
  sensorkop krijgt 3,3 V via de FPC en genereert zelf 2,8 / 1,8 / 1,05 V
- Alle onderdelen te bestellen bij DigiKey (zie BOM.csv)

## Architectuur (twee boards)
1. **Sensor-head PCB** (`design/sensor-head.md`) — AR0822 + 24 MHz kristal + 3 LDO's +
   Molex 22-pins 0,5 mm FPC-connector. Past in de filmholte (board ≤ 20 × 24 mm, ≤ 1,0 mm dik).
2. **Carrier board** (`design/carrier.md`) — Pi Zero 2 W + LiPo + lader + boost + sluiterknop.
   Komt in de lege ruimte waar de opneemspoel zat.

## Bestanden
- `BOM.csv` — complete stuklijst met DigiKey artikelnummers (MPN + DigiKey PN waar geverifieerd)
- `design/sensor-head.md` — PCB-spec, pinout, layoutregels voor de sensorkop
- `design/carrier.md` — carrier-board spec en bedrading

## Belangrijke aandachtspunten
- **Kleur vs mono**: gebruik `AR0822NPSC10SMTA0-DR` (RGB). De `NPSM`-variant is monochroom.
- **Driver-risico**: controleer of jouw Pi-kernel een AR0822-driver heeft (mainline heeft
  o.a. AR0521/IMX477). Zo nee: importeer een device-tree overlay gebaseerd op een verglijkbare
  onsemi-sensor, óf gebruik de Basler daA3840-30mc (zelfde AR0821/822-klasse) als fallback.
- **Stroombudget**: de 3,3 V-pin van de CSI-kabel is gedeeld; de AR0822 trekt bij 4K30
  enkele honderden mA. Houd foto's op lagere resolutie/fps indien de Pi reset.
- **Soldeerwerk**: PBGA 1,0 mm pitch — hot-air + stencil, of laat assembleren bij JLCPCB.
- **IR-cut filter**: lijm een dun IR-cut glaasje (bijv. 12×10 mm) over de sensor voor
  natuurgetrouwe kleuren.
- **Lichtdichtheid**: de 3D-geprinte back/cartridge moet met vilt/foam afgedicht zijn.

## KiCad-project (`kicad/`)
- `110-digital-back.kicad_pro` — projectbestand (KiCad 8/9)
- `sensor-head.kicad_sch` — schema sensorkop (AR0822 + LDO's + kristal + MIPI-connector)
- `sensor-head.kicad_pcb` — PCB 18×22 mm met outline + placing (routing in KiCad afmaken)
Open in KiCad 8/9. Let op: AR0822-symbol is vereenvoudigd — exacte ball-map uit de onsemi datasheet halen.
