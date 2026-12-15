# House power feed processor

English · [Русский](README.ru.md)

ESP32-C3 controller for a backup power system with a Hyundai DHY 8500LE generator. It detects mains loss, drives external contactor coils and provides start and charging connections for the generator’s ATS interface.

![KiCad 3D render of the current controller and front-panel sections](Documents/images/board-3d.png)

*3D render of the current `resize-pcb` layout. Both sections are shown as laid out in KiCad.*

## System diagram

[![Generator backup power system block diagram](Documents/images/generator-diagram.png)](Generator.pdf)

[Open the English diagram as a PDF](Documents/Generator.pdf) · [Controller repository](https://github.com/abel-msk/House-power-feed-processor) · [Backup UPS repository](https://github.com/abel-msk/Backup-UPS-12v-Compact)

## What it does

- **Mains failure:** the mains detector activates `BAT_SW_ON` immediately. The ESP32 asserts `G_START` after delay **t** (0 s by default), then asserts `GEN_SW_ON` after delay **x** measured from the start command.
- **Mains return:** both contactor commands are removed immediately. The ESP32 holds `G_START` for delay **y**, then removes it. If the mains return before the start command, the pending automatic start is cancelled.
- **Front panel:** the layout includes status LEDs, a rotary encoder and a 3.3 V I²C OLED. The timing sequence describes the intended firmware behavior. This repository contains the KiCad hardware project.

## Connections

| Ref. | Function |
|---|---|
| **J3** | AC mains presence input for the optocoupler detector. |
| **J4** | Backed-up 12 V DC input. U2 generates the 3.3 V logic supply. |
| **J2** | Switched 12 V outputs for the BAT and GEN contactor coils. |
| **J5** | [Hyundai generator ATS interface](#j5-generator-ats-pinout). |
| **J6/J7**, **J8/J9** | Main board and front-panel interconnects for power and signals. |

The [12/24 V coil supply notes](Documents/Питание%20катушек%2012%20и%2024%20В.md) describe an optional design for 24 V coils.

## J5 generator ATS pinout

J5 is the controller-side 3-pin, 5.0 mm pitch connector. Pin 1 has a rectangular pad on the PCB.

| J5 pin | Signal | Function |
|---|---|---|
| **1** | `GND` | Common 0 V return for both ATS signals. |
| **2** | `G_CHARGE` | Continuous +12 V from J4 through fuse F2 while J4 is powered. Feeds the generator's starter-battery charging circuit. Named `FUSED_12V` in KiCad. |
| **3** | `G_START` | Switched +12 V from Q7. It requests startup and keeps the generator running while asserted. Removing +12 V requests shutdown. |

These are the pin numbers on the controller PCB. Check the corresponding contacts on the Hyundai DHY 8500LE end of the ATS cable before connecting it.

![Reference numbering of the three-pin Hyundai ATS socket, viewed from the front with the key at the top](Documents/images/hyundai-ats-connector.png)

The drawing shows the circular socket on the generator side. Compare it with the molded pin numbers on your unit. [Reference socket photo](https://www.gencontrol.co.uk/timer-and-wireless-control.html)

## Enclosure

![DIN-rail enclosure pictured in the DIN-72 × 87.5 mm KiCad template](Documents/images/enclosure.png)

[View the enclosure on AliExpress](https://aliexpress.ru/item/1005013489933931.html?sku_id=12000061323322890)

The enclosure photo comes from the **DIN‑72 × 87.5 mm** KiCad template. The template gives a **50 × 50 mm** mounting pattern for the main board. The current KiCad layout shows both sections within a common **99.314 × 82.550 mm** outline. Check the fit and mounting of the individual sections against the physical enclosure.

## KiCad files

- [Project](../House%20power%20feed%20processor.kicad_pro)
- [Main schematic](../House%20power%20feed%20processor.kicad_sch) · [Mains detector](../sensor220.kicad_sch)
- [PCB layout](../House%20power%20feed%20processor.kicad_pcb)

The layout is under development. Before fabrication, verify the final board outlines, DRC, mains isolation clearances and enclosure fit.
