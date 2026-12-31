# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Semantic Versioning](https://semver.org/) (tags without a "v").

## [Unreleased]

### Added

-   Project started from the kicad-kibot skill (KDT template, KiCad 10)
-   Complete schematic (137 parts): STM32U585 + LR2021 radio (868 MHz and 2.4 GHz), TPS25947 input protection,
    ADP7118 and LT3045 rails, 32 MHz TCXO, software antenna switch, RGB LED
-   Board outline for the Framework Expansion Card (26 x 30 mm, 0.8 mm) with a first placement, not routed
-   Complete 6-layer routing: radio, antenna lines, USB, supplies and STM32. DRC: 0 open connections, 0 clearance errors
-   Ten test pads (TP1 to TP10, 0.8 mm) on the bottom side
-   Silkscreen: name and serial number panels, antenna connector and test pad labels, pin 1 marks. No ink in the antenna
    clearance area
-   Shield cover SH2 (Laird BMI-S-202-C-20) in the schematic and in the bill of materials
-   CE and crossed-out bin logos on the bottom silkscreen, prepared for a later version. The card is not certified
-   Eleven ground vias near J1, J3, J4 and D3

### Changed

-   Board stack-up from 4 to 6 layers (0.8 mm)
-   Radio shield: Laird BMI-S-202 frame, between the two screws
-   Side-view RGB LED, footprints of the radio parts as in the Semtech reference
-   On-board 2.4 GHz antenna (ANT2): matching parts L116 and C141 now 0.4 mm from the antenna pad (4.6 mm before), as in
    the Walsin datasheet. Ground vias around the antenna line moved
-   C22 (VBUS at the USB-C plug): 50 V part, 16 V before
-   R112 (868 MHz line): 5.6 ohm, 0402, 100 mW. Before: 5.62 ohm, 0201, 50 mW
-   Shield frame SH1 is now a fitted part

### Fixed

-   Solder paste added on the pads of ANT2, J3 and J4: it was missing

### Removed
