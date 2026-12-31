<p align="center" width="100%">
  <img alt="Logo" width="25%" src="Logos/LOGO.svg">
</p>

<h1 align="center">FieldLink Card</h1>

<p align="center">
  Long-range radio card for robots, in the format of a Framework Laptop Expansion Card<br>
  868 MHz and 2.4 GHz · Semtech LR2021 · STM32U585 · USB-C
</p>

<p align="center">
  A project of <a href="https://opentrustlab.vercel.app/">Open Trust Lab</a>
</p>

<p align="center" width="100%">
  <a href="LICENSE">
    <img alt="License: CERN-OHL-P v2" src="https://img.shields.io/badge/License-CERN--OHL--P%20v2-blue">
  </a>
  <img alt="KiCad 10" src="https://img.shields.io/badge/KiCad-10-brightgreen">
  <img alt="Revision A" src="https://img.shields.io/badge/Revision-A-lightgrey">
  <img alt="Status: design, not built yet" src="https://img.shields.io/badge/Status-Design%2C%20not%20built%20yet-orange">
</p>

<p align="center">
  <img alt="FieldLink Card, 3D animation" src="Images/FieldLink-Card_rev-A-spin.webp" width="60%">
</p>

<p align="center">
  <img alt="FieldLink Card, radio side" src="Images/FieldLink-Card_rev-A-view_top.png" width="45%">
&nbsp; &nbsp; &nbsp; &nbsp;
  <img alt="FieldLink Card, microcontroller side" src="Images/FieldLink-Card_rev-A-view_bottom.png" width="45%">
  <br><sub>3D renders. Left: radio side, shown without its shield. Right: microcontroller and power supplies.</sub>
</p>

***

## Overview

When a robot goes out of Wi-Fi range, the laptop loses it. **FieldLink Card** is the laptop side of a long-range radio link: it goes into an Expansion Card slot, and external antennas connect to the two MMCX connectors at its end.

- **Two bands on one radio chip**: 868 MHz for range, 2.4 GHz for speed (LoRa, FSK and FLRC).
- **No USB bridge**: the microcontroller connects directly to the USB port of the laptop.
- **Three antenna paths**: one MMCX connector for each band, and a 2.4 GHz antenna on the board for short range.
- **Protected input**: the card disconnects itself if the USB voltage is too high.

***

## Status

> [!WARNING]
> **This revision has never been built. Do not order it yet:** the checks before the first prototype are not finished. The figures on this page are design, datasheet or calculated values, not measurements.

| Area | State |
| --- | --- |
| Schematic | Complete, 138 parts. ERC: 0 |
| PCB | Routed, 6 layers, 0 open connections, 0 differences with the schematic |
| DRC | 84 errors: 81 courtyard overlaps (very dense placement) and 3 gaps in the USB pair. 83 warnings: footprints different from the library |
| Bill of materials | Manufacturer and part number on every fitted part |
| Firmware | Not in this repository yet |
| Prototype | Not built |
| CE marking | None. The card is not a certified radio product. The CE logo on the silkscreen is only prepared for a later version: it does not show conformity |

***

## Block diagram

```mermaid
flowchart LR
    USB["J1<br>USB-C plug"] --> ESD["U4<br>USB filter + ESD"]
    ESD <--> MCU["U1<br>STM32U585"]
    MCU <-->|SPI| RADIO["U2<br>LR2021"]
    RADIO --> M868["868 MHz matching<br>1 dB attenuator"] --> J3["J3<br>MMCX 868 MHz"]
    RADIO --> M24["2.4 GHz matching"] --> SW["U7<br>antenna switch"]
    SW --> J4["J4<br>MMCX 2.4 GHz"]
    SW --> ANT2["ANT2<br>chip antenna"]
    USB -->|5 V| EF["U6<br>input protection"]
    EF --> L1["U5<br>3.3 V, MCU"] --> MCU
    EF --> L2["U3<br>3.3 V, radio"] --> RADIO
```

***

## Specifications

| Parameter | Value |
| --- | --- |
| Radio | Semtech LR2021: LoRa, FSK, FLRC |
| Bands on this board | 868 MHz (EU868, 863–870 MHz) and 2.4 GHz |
| Radio chip limits (datasheet) | Up to +22 dBm at 868 MHz and +12 dBm at 2.4 GHz, FLRC up to 2.6 Mbit/s. The legal limits are lower, see [Radio rules](#radio-rules) |
| Radio clock | 32 MHz TCXO, Epson TG2016SMN |
| Microcontroller | STM32U585CIU6: Cortex-M33, 160 MHz, 2 MB flash, TrustZone, AES |
| Host interface | USB 2.0 full speed, on a USB-C plug |
| Supply | 5 V from the laptop, about 150 mA in transmission (estimate at +22 dBm) |
| Input protection | TPS259470A: on between 3.94 V and 6.15 V, current limit 0.5 A |
| Supply rails | ADP7118, 3.3 V for the microcontroller. LT3045, 3.3 V for the radio, switched by the firmware |
| RF connectors | 2 × MMCX female, Würth 66012202111305 |
| On-board antenna | 2.4 GHz, Walsin RFANT3216120A5T |
| Shield | Laird BMI-S-202 frame and cover, 16.5 × 16.5 mm, soldered by hand |
| Board | 26 × 29.7 mm, 0.8 mm, 6 layers, ENIG, 50 Ω controlled impedance (JLCPCB stack-up JLC06081H-2116) |
| Fixing | 2 open notches for M2 screws |

### Antennas

| Port | Band | Use |
| --- | --- | --- |
| J3 | 868 MHz | External antenna, for range |
| J4 | 2.4 GHz | External antenna |
| ANT2 | 2.4 GHz | On the board, for bench tests and short range only |

The firmware selects J4 or ANT2 with the switch U7. There is no 868 MHz antenna on the board: **connect an antenna to J3 before you transmit at 868 MHz.**

***

## Simulations

> [!NOTE]
> **These results are calculated, not measured.** Heat, signal and current use the real copper of the board (27 December 2026). The wave uses a simplified laptop and a simple antenna. The first prototype must confirm these results.

<p align="center">
  <img alt="Heat in the board, radio on 10 % of the time" src="Images/Simulation/heat.webp" width="45%">
&nbsp;
  <img alt="868 MHz signal from the radio chip to the antenna connector" src="Images/Simulation/signal.webp" width="45%">
</p>
<p align="center">
  <img alt="868 MHz wave around the laptop" src="Images/Simulation/wave.webp" width="45%">
&nbsp;
  <img alt="Supply current in the six copper layers" src="Images/Simulation/current.webp" width="45%">
</p>

| Question | Calculated result |
| --- | --- |
| Hottest point, radio idle | 37 °C in 25 °C air |
| Hottest point, radio transmitting 10 % of the time | 43 °C in 25 °C air, 69 °C in 45 °C air |
| Hottest point, radio transmitting 50 % of the time | 87 °C in 45 °C air |
| Hottest point, radio transmitting all the time at full power | 111 °C in 45 °C air with a plastic shell, 91 °C with an aluminium shell. **Too hot: the firmware must limit the transmission time** |
| Largest voltage drop in the supply copper | 6 mV |
| Voltage peak when the card is plugged in | 8.4 V, for 28 V permitted by the input protection |
| Impedance of the USB pair | 83 to 90 Ω, for a target of 90 Ω |

The heat animation uses a simpler model that follows the time: it gives 72 °C where the table gives 69 °C.

**Not settled by calculation:** the 2.4 GHz matching, the resistance to electrostatic discharge and the radio emissions. These points need measurements on a real board.

Tools: OpenFOAM for the heat, openEMS for the wave around the laptop, our own FDTD solver for the signals in the board, Blender for the pictures.

***

## Schematic

| Sheet | Content |
| --- | --- |
| [STM32U585 - MCU and USB](<STM32U585 - MCU and USB.kicad_sch>) | Microcontroller, 32.768 kHz crystal, RGB status LED |
| [LR2021 - Radio](<LR2021 - Radio.kicad_sch>) | Radio, TCXO, matching networks, antenna switch, shield. The matching is based on the Semtech reference design (board e788v01a) |
| [Power Supply - Analog Rails](<Power Supply - Analog Rails.kicad_sch>) | Input protection and the two 3.3 V regulators |
| [Connectors](<Connectors.kicad_sch>) | USB-C plug, USB filter, MMCX connectors, programming port |
| [Holes - Fiducials](<Holes - Fiducials.kicad_sch>) | M2 notches |

To read the schematic without KiCad, open the [PDF](Schematic/FieldLink-Card_rev-A-schematic.pdf). Each sheet has notes that explain the design choices, the calculations and the layout rules.

### Programming and test points

| Point | Signal |
| --- | --- |
| J2 | SWD, Tag-Connect TC2030-NL: 1 = +3V3, 2 = SWDIO, 3 = NRST, 4 = SWCLK, 5 = GND, 6 = SWO |
| TP1, TP2, TP3, TP4 | VBUS, +3V3, +3V3_RF, GND |
| TP5 | BOOT0: connect it to +3V3 at reset to start the USB boot loader of the STM32 |
| TP6, TP7 | UART TX and RX, 3.3 V |
| TP8, TP9, TP10 | Internal supplies of the radio: VR_PA, VDCC, LR_VBAT |

Remove the cover of the shield before you connect the J2 cable: one of its alignment pins comes out under the cover.

***

## Open the project

1. Install **KiCad 10**. Older versions cannot open these files.
2. Clone the repository and open `FieldLink-Card_rev-A.kicad_pro`.

The symbols and footprints are in `lib/`. The 3D model of the USB-C plug (Molex 105444-0001) is not included, because its licence has not been checked yet: the 3D viewer shows the board without the plug.

| Folder | Content |
| --- | --- |
| `lib/` | Symbols, footprints and 3D models |
| `Images/` | Renders and simulation animations |
| `kibot_yaml/`, `kibot_resources/` | Automatic generation of the documents with [KiBot](https://github.com/INTI-CMNB/KiBot) |
| `Templates/`, `Logos/` | Drawing sheets and logos |

Changes are listed in the [CHANGELOG](CHANGELOG.md). To report a problem or propose a change, read [CONTRIBUTING](CONTRIBUTING.md). Work is done on the `dev` branch, then merged into `main`.

> `README.md` is generated from `kibot_resources/templates/readme.txt`. Edit the two files together.

***

## Radio rules

The radio chip can transmit more power than the law permits. The person who transmits is responsible for the local rules. In Europe, the design uses these limits:

- **868 MHz**: 25 mW ERP (14 dBm) and 1 % duty cycle in most sub-bands.
- **2.4 GHz**: 10 dBm EIRP.

The hardware does not enforce these limits: the firmware must do it.

***

## License

Hardware: **CERN Open Hardware Licence Version 2 – Permissive** ([CERN-OHL-P v2](LICENSE)). You can use, change, make and sell this design. Keep the notices, and say what you changed. The design comes without any warranty.

Copyright 2026 Dimitry Siebert, Open Trust Lab. Source: <https://github.com/foukouda/FieldLink-Card>

The KiBot configuration comes from the KDT_Hierarchical_KiBot template by Nguyen Vincent (MIT licence). The board outline comes from the [Framework Expansion Card templates](https://github.com/FrameworkComputer/ExpansionCards) (CC BY 4.0).

*FieldLink is an independent project. It is not made, approved or supported by Framework Computer Inc. or Semtech. Framework is a trademark of Framework Computer Inc. LoRa is a trademark of Semtech Corporation.*
