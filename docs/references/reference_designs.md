# Reference Designs

Last updated: 22.12.2026

This document lists the main technical sources used in the preliminary research of the FPGA educational platform for BPC-DE1. Manufacturer documentation is used for device specifications, pin assignments and electrical limits. Existing hardware projects are used to study implementation methods. Supplier listings are used separately for cost and availability comparisons.

## 1. Educational requirements

| Source | Relevance to the project |
|---|---|
| [DE1 Verilog examples by Tomas Fryza](https://github.com/tomas-fryza/verilog-examples) | Laboratory exercises, HDL modules and teaching workflow |
| [Platform requirements](../requirements/README.md) | Educational scope and functional requirements |
| [Peripheral requirements](../peripherals.md) | Laboratory and group project peripheral inventory |

## 2. FPGA documentation

| Manufacturer | Document or resource | Application |
|---|---|---|
| Gowin | [GW1N product documentation](https://www.gowinsemi.com/en/product/littlebee_fpga/) and [GW1N datasheet DS100-3.3.4E](../datasheets/DS100E-3364107.pdf), 13.11.2026 | Logic resources, memory, configuration and electrical characteristics |
| Gowin | [GW1N-9 Pinout UG114, Rev. 1.9E](../datasheets/UG114E.pdf), 30.04.2025 | LQ144 package pins, I/O banks and alternate functions |
| Gowin | UG103-2.9.7E, 22.09.2026, available through the [manufacturer documentation database](https://www.gowinsemi.com/en/document/main/database/1750/?page=1) | GPIO standards and bank voltage constraints |
| Lattice | [ECP5 and ECP5-5G documentation](https://www.latticesemi.com/Products/FPGAandCPLD/ECP5), FPGA-DS-02012 and FPGA-SC-02033 Rev. 2.0 | Device resources, TG144 package and pin functions |
| Lattice | FPGA-TN-02039 Rev. 2.3, FPGA-TN-02032 Rev. 1.4 and FPGA-TN-02035 Rev. 1.3, available from the ECP5 product documentation | Configuration, I/O standards and high-speed interfaces |
| Lattice | [iCE40 UltraPlus](https://www.latticesemi.com/en/Products/FPGAandCPLD/iCE40UltraPlus) and [iCE40 LP/HX](https://www.latticesemi.com/en/Products/FPGAandCPLD/iCE40) | Comparison with smaller FPGA families |
| AMD | [7 Series FPGAs Data Sheet: Overview, DS180 v2.6.1](https://docs.amd.com/api/khub/documents/2LByHkO~nSZXcei2D55fTg/content), 08.09.2020 | Artix-7 and Spartan-7 resource and package comparison |
| Cologne Chip | [GateMate documentation](https://www.colognechip.com/programmable-logic/gatemate/), DS1001 and device-specific pin lists | GateMate A1 and A2 resources, GPIO voltage limits and pin functions |
| Altera | [Cyclone IV Device Handbook](https://cdrdv2-public.intel.com/653974/cyclone4-handbook.pdf) | Cyclone IV E resources, clocking and configuration |

## 3. FPGA module documentation

| Module | Technical source | Application |
|---|---|---|
| Numato Narvi S7 | [User guide and schematic](https://numato.com/docs/narvi-spartan-7-fpga-module/), [GPIO Easy Reference](https://numato.com/wp-content/uploads/2018/06/Narvi_GPIO_Easy_Reference1.pdf) | Connector pin mapping and bank supplies, using the documented V2.0 schematic |
| Trenz TE0712 | [Technical reference manual](https://wiki.trenz-electronic.de/display/PD/TE0712+TRM), [hardware resources](https://wiki.trenz-electronic.de/display/PD/TE0712+Resources) | Examined assembly TE0712-03-42I36-A, mating connectors and carrier requirements |
| Trenz TEG2000 | [Technical reference manual](https://wiki.trenz-electronic.de/display/PD/TEG2000+TRM), [hardware resources](https://wiki.trenz-electronic.de/display/PD/TEG2000+Resources) | Examined assembly TEG2000-01-A1I-1A, GPIO domains and level translation |
| Machdyne Sechzig | [Hardware repository](https://github.com/machdyne/sechzig) | Edge connector, module revisions and carrier design |
| MuseLab iCESugar-Pro | [Hardware repository](https://github.com/wuxx/icesugar-pro) | ECP5 module, programming and extension board |
| apfaudio SoldierCrab | [Hardware repository](https://github.com/apfaudio/soldiercrab) | M.2 module interface and accessible I/O |
| Sipeed Tang Primer 20K | [Manufacturer documentation](https://wiki.sipeed.com/hardware/en/tang/tang-primer-20k/primer-20k.html) | SO-DIMM core module and Dock expansion |
| Digilent Cmod A7 | [Resource center](https://digilent.com/reference/programmable-logic/cmod-a7/start) | DIP connector, Pmod and programming interface |
| Digilent Cmod S7 | [Resource center](https://digilent.com/reference/programmable-logic/cmod-s7/start) | Spartan-7 module and available digital I/O |

Additional module families and product links are listed in the [FPGA module comparison](FPGA_modules_comparison.md).

## 4. Expansion and digital video interfaces

| Source | Application |
|---|---|
| [Digilent Pmod Interface Specification v1.2.0](https://digilent.com/reference/_media/reference/pmod/pmod-interface-specification-1_2_0.pdf) | Connector layout, signal count and electrical interface |
| [Digilent Pmod modules](https://digilent.com/shop/products/fpga-boards/expansion-modules/pmods/) | Examples of educational peripheral modules |
| [TI TFP410 datasheet, SLDS145D](https://www.ti.com/lit/ds/symlink/tfp410.pdf) | Parallel digital video inputs and DVI/TMDS transmitter characteristics |
| [TI TFP410 errata, SLLZ030A](https://www.ti.com/lit/er/sllz030a/sllz030a.pdf) | Device limitations and corrections |
| [TI TFP410 design notes, SLLA135](https://www.ti.com/lit/an/slla135/slla135.pdf) | TMDS PCB routing and layout considerations |
| [1BitSquared Pmod Digital Video Interface](https://1bitsquared.de/products/pmod-digital-video-interface) and [hardware repository](https://codeberg.org/icebreaker-fpga/icebreaker-pmod) | Example of an external digital video transmitter connected through two Pmods |
| [Machdyne DDMI](https://github.com/machdyne/ddmi/) | Digital video expansion reference |

These sources were used to evaluate removable video modules. The current design uses the 1BitSquared 12-bit DVI module connected through two Pmod connectors. The TFP410 is one possible transmitter used on this module, but the exact installed device is not confirmed. Its documented video capability does not establish full HDMI compliance or successful operation of the proposed PCB.

## 5. Existing hardware reference designs

| Project | Source | Relevance to this design |
|---|---|---|
| devchip-fpga-board-toolkit | [GitHub repository](https://github.com/Niccc8/devchip-fpga-board-toolkit) | Recommended by the supervisor on 30.11.2026. Detailed technical review pending |
| iCEBreaker | [Hardware repository](https://codeberg.org/icebreaker-fpga/icebreaker), [project page](https://www.crowdsupply.com/1bitsquared/icebreaker-fpga) | Educational FPGA board, modular peripherals and expansion interfaces |
| ULX3S | [Hardware repository](https://github.com/emard/ulx3s), [Radiona project page](https://radiona.org/ulx3s/) | ECP5 board design, GPIO expansion and digital video |
| Olimex GateMateA1-EVB | [Open hardware resources](https://www.olimex.com/Products/FPGA/GateMate/GateMateA1-EVB/open-source-hardware) | GateMate power supply, GPIO and level translation |
| Olimex iCE40HX8K-EVB | [Manufacturer resources](https://www.olimex.com/Products/FPGA/iCE40/) | iCE40 hardware and programming interface |
| SandFlat | [Hardware repository](https://github.com/apfaudio/sandflat) | SoldierCrab carrier PCB, Pmod interfaces and GPDI video. The R1.0 prototype has documented limitations |
| Machdyne Chopin | [Product documentation](https://machdyne.com/product/chopin-motherboard/) | Sechzig module carrier and expansion connectors |
| Tang Primer 20K Dock | [Sipeed documentation](https://wiki.sipeed.com/hardware/en/tang/tang-primer-20k/primer-20k.html) | Core module carrier, peripheral connectors and video output |
| Numato Mimas ECP5 Mini | [User documentation](https://numato.com/docs/mimas-ecp5-mini-fpga-development-board/) | ECP5 power, programming and GPIO breakout examples |

Complete development boards in this table are reference designs only. They are not candidates for replacing the custom educational PCB deliverable. A reference circuit must be checked against the selected device, voltage domain and PCB requirements before reuse. Repository revisions and licenses should be recorded before incorporating design files or code.

## 6. Commercial information

Dated supplier observations are recorded separately in the [FPGA comparison](FPGA_comparison.md) and [FPGA module comparison](FPGA_modules_comparison.md). These observations are not permanent technical specifications or guaranteed purchase prices. Cost comparisons must distinguish unit price, VAT, shipping, assembly and the total cost of the finished board.

## 7. Related project documentation

- [Architecture comparison](../architecture/architecture_comparison.md)
- [Technical feasibility analysis](../architecture/technical_feasibility.md)

The local datasheet directory currently contains the two Gowin documents linked in Section 2. Other manufacturer documents are referenced through their official sources. This source register supports preliminary engineering research and does not replace the academic bibliography of the thesis.
