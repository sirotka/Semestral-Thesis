# Comparison of FPGA Modules

This document compares FPGA modules for a new custom educational carrier PCB intended for BPC-DE1. The module-based architecture was selected for the current implementation. Complete development boards are reference designs only, not implementation alternatives. Manufacturer I/O counts describe advertised resources, not independently verified usable GPIO. The MuseLab iCESugar-Pro module has been selected for the custom carrier PCB. The exact module revision and purchasing status still require confirmation.

The comparison reflects the project research checkpoint of 23.11.2026 and the supplier observations listed in Section 5. Selected manufacturer documentation was checked again on 30.11.2026.

## 1. FPGA, Memory, and Module Connectors

| Manufacturer and Module | FPGA | Exposed FPGA I/O | Module Connector | External Memory and Clock | Programming |
| ---|---|---|---|---|---|
| Numato [Narvi S7](https://numato.com/product/narvi-spartan-7-fpga-module/), NLFX1007-MB | Spartan-7 XC7S50, CSGA324, speed grade -1 | 130 advertised FPGA I/O | Multi-pin headers, male on bottom for this SKU | 2 Gbit DDR3, 128 Mbit QSPI Flash, 100 MHz oscillator | USB via FT2232H, JTAG, Vivado |
| Trenz [TE0712-03-42I36-A](https://wiki.trenz-electronic.de/display/PD/TE0712+Resources) | Artix-7 XC7A35T-2FGG484I | 128 HR I/O listed for this assembly, including shared-function pins to be checked | 3 Samtec LSHM board-to-board connectors | 1 GB DDR3, 32 MB Flash, Si5338 clock generator | JTAG via connectors, Vivado |
| Trenz [TEG2000-01-A1I-1A](https://www.trenz-electronic.de/en/FPGA-module-with-GateMate-A1-from-Cologne-Chip-16-MByte-QSPI-Flash-4-x-5-cm/TEG2000-01-A1I-1A) | GateMate CCGM1A1 | 116 native-bank GPIO in the family TRM, plus separately listed translated and special signals. Exact assembly mapping remains open | 2 board-to-board connectors | 16 MB QSPI Flash, clock source, power supply | JTAG, Yosys, and nextpnr |
| Machdyne [Sechzig ML1](https://machdyne.com/product/sechzig-ml1-compute-module/) | Lattice ECP5-45F | The exact number of available GPIOs on the connector is not specified | 60-pin edge connector | Memory and clock configuration depends on the version | JTAG, Yosys, and nextpnr |
| Machdyne [Sechzig ML2](https://machdyne.com/product/sechzig-ml2-compute-module/) | Lattice ECP5-45F | The number of available GPIOs depends on the pin assignments of the connector | 60-pin edge connector | Memory and configuration as shown in the schematic for the corresponding version | JTAG, Yosys, and nextpnr |
| MuseLab [iCESugar-Pro](https://www.tindie.com/products/johnnywu/icesugar-pro-fpga-development-board/) | Lattice ECP5-25F, BG256 | 106 GPIOs as described in the project | SO-DIMM 200 | 32 MB SDRAM, 32 MB SPI Flash, 25 MHz | iCELink via USB-C, Yosys, and nextpnr |
| apfaudio [SoldierCrab R3](https://github.com/apfaudio/soldiercrab) | Lattice ECP5-25F, BG256 | 47 GPIOs according to the project documentation | M.2 E-key | 32 MiB RAM, 16 MB SPI Flash, 48 MHz | JTAG, open-source HDL toolchain |
| Sipeed [Tang Primer 20K Core](https://wiki.sipeed.com/hardware/en/tang/tang-primer-20k/primer-20k.html) | Gowin GW2A-LV18 | Published descriptions list 103 and 117 signals, depending on the counting method | SO-DIMM 204 | DDR3, Flash, clock source | Gowin EDA, boot via Dock or programmer |
| Digilent [Cmod A7-35T](https://digilent.com/shop/cmod-a7-35t-breadboardable-artix-7-fpga-module/) | Artix-7 XC7A35T | 44 DIP digital signals and 8 Pmod signals according to the documentation | DIP and Pmod | QSPI Flash, clock generator | USB-JTAG, Vivado |
| Digilent [Cmod S7](https://digilent.com/shop/cmod-s7-breadboardable-spartan-7-fpga-module/) | Spartan-7 XC7S25, module 410-376 | 32 digital I/O pins on DIP, with additional Pmod signals available | DIP and Pmod | Flash, clock generator | USB-JTAG, Vivado |
| Numato [Neso A7](https://numato.com/product/neso-artix-7-fpga-development-board) | Artix-7 XC7A100T | 140 I/O according to the published specifications | Multi-pin headers | RAM, Flash, clock source | USB, JTAG, Vivado |
| Numato [Skoll K7](https://numato.com/product/skoll-xilinx-kintex-7-usb-ready-to-go-fpga-module) | Kintex-7 XC7K70T | 150 I/O according to published specifications | Multi-pin connectors | Flash, clock source | USB, JTAG, Vivado |
| Trenz [TE0873](https://wiki.trenz-electronic.de/display/PD/TE0873+Resources) | Spartan UltraScale+, depends on part number | Exact value for selected part number not specified | Board-to-board | Memory and configuration depend on build | Vivado |
| Enclustra [Mars AX3](https://www.enclustra.com/en/products/fpga-modules/) | Artix-7, depends on part number | Up to 108 I/Os per previously discussed specification | SO-DIMM 200 | RAM, Flash, and clock source vary by variant | Vivado |
| Enclustra [Mercury+ KX2](https://www.enclustra.com/en/products/fpga-modules/) | Kintex-7, depends on part number | Up to 216 I/O per previously discussed specification | Board-to-board | DDR, Flash, and clock source vary by variant | Vivado |
| Critical Link [MitySOM Cyclone 10](https://www.criticallink.com/) | Intel Cyclone 10 LP or GX, depending on the variant | Up to 180 or 192 I/O in published variants | SO-DIMM or board-to-board, depending on the variant | DDR, configurable memory, clock sources | Quartus |

## 2. FPGA Internal Resources and Module Hardware

| Module | FPGA Clock | FPGA Hardware Blocks | Interface Implementation | Individual Module Components |
| ---|---|---|---|---|
| Narvi S7 | PLL, MMCM, Spartan-7 global clock network | DSP48E1, BRAM, XADC | I²C, SPI, and UART implemented via HDL or IP | FT2232H, DDR3, QSPI Flash, oscillator |
| TE0712 | PLL, MMCM, BUFG in Artix-7 | 90 DSP48E1, 1,800 Kbit BRAM, XADC | I²C, SPI, and UART via HDL or IP | 1 GB DDR3, 32 MB Flash, Si5338, auxiliary CPLD |
| TEG2000 | 4 PLLs in GateMate A1 | 20,480 CPEs, 1,280 Kbit of on-chip RAM | I²C, SPI, and UART via HDL or soft IP | 16 MB QSPI Flash, level shifters, regulators |
| Sechzig ML1 and ML2 | PLLs and global clock networks on the ECP5-45F | EBR and hardware multipliers from the ECP5 family | I²C, SPI, and UART via HDL or IP | Flash, memory, and oscillator depending on the board version |
| iCESugar-Pro | 2 PLLs in ECP5-25F | 28 18×18 multipliers, 1,008 Kbit EBR | I²C, SPI, and UART via HDL or IP | 32 MB SDRAM, 32 MB SPI Flash, iCELink, RGB LED |
| SoldierCrab R3 | 2 PLLs in ECP5-25F | 28 18×18 multipliers, 1,008 Kbit EBR | I²C, SPI, and UART via HDL or IP | RAM, SPI Flash, clock source |
| Tang Primer 20K Core | PLL and clock networks on the Gowin GW2A | BSRAM and hardware DSP resources on the GW2A | Support for interfaces via IP depends on the specific FPGA | DDR3, Flash, clock source |
| Cmod A7 | PLL, MMCM, and BUFG in Artix-7 | 90 DSP48E1, 1,800 Kbit BRAM, XADC | I²C, SPI, and UART via HDL or IP | USB-JTAG/UART bridge, Flash, and clock source |
| Cmod S7 | PLL, MMCM, Spartan-7 global clock network | DSP48E1, BRAM, XADC | I²C, SPI, and UART via HDL or IP | USB-JTAG, Flash, clock source |
| Neso A7 and Skoll K7 | PLL and MMCM specific to the FPGA | DSP48E1, BRAM, XADC, capacity depends on the device | Serial controllers are typically implemented via HDL or IP | USB interface, Flash, RAM depending on the configuration |
| TE0873, Mars AX3, Mercury+ KX2, MitySOM | Resources depend on the specific FPGA part number | DSP blocks, RAM, and other specialized resources depend on the device | The availability of hard IP is determined by the installed chip | Memory, configuration, and auxiliary ICs depend on the part number |

## 3. I/O, Power, and Peripheral Connections

| Module | I/O Voltage and Connector Limits | Use with Pmod and Video Module |
|---|---|---|
| Narvi S7 V2.0 | Banks 14, 15, 16, and 35 have a VCCO of 3.3 V. Bank 34 has a VCCO of 1.5 V in the circuit under investigation | 3.3 V banks are potential Pmod resources. Bank 34 requires level matching for 3.3 V operation. Full pin and bank assignment remains unverified |
| TE0712-03-42I36-A | Carrier supplies VCCIO for applicable banks. Check Banks 15 and 16 and whether Bank 13 contacts are unconnected in the examined assembly. JM1, JM2 and JM3 require a variant-specific map | Custom routing of Pmod and video signals is possible, taking into account bank voltage, occupied pins, and GTP functions |
| TEG2000-01-A1I-1A | The A1I-1A schematic lists VCCIOA/C/D supply domains of 1.1 to 2.7 V. The family TRM lists six translated 3.3 V signals separately from native GPIO. Check the exact assembly before assigning them | For two 3.3 V Pmods, a sufficient number of bidirectional level shifters will be required. The built-in shifted lines are not sufficient for all educational interfaces |
| Sechzig ML1 and ML2 | Of the 60 pins on the edge connector, some are used for power and service signals | The number of available GPIOs is fewer than the number of physical pins on the connector |
| iCESugar-Pro | SO-DIMM 200. Compatible levels are determined by the VCCIO bank and the module's pinout | The advertised 106 GPIO exceed the illustrative 50-signal budget, but usable voltage domains must be checked. SO-DIMM is disfavored for teaching use |
| SoldierCrab R3 | M.2 E-key. 47 GPIOs announced | The advertised 47 GPIO fall three short of the illustrative 50-signal budget. A different video or peripheral allocation could change this result |
| Tang Primer 20K Core | SO-DIMM 204. Pin availability depends on the selected Core and Dock configuration | For Pmods and the 16-line video interface, reserved memory and configuration signals must be accounted for |
| Cmod A7 | Separate DIP and Pmod. The number of available signals is limited by the pinout | 44 DIP digital I/O plus eight signals on the module Pmod give 52 nominal digital connections, not 52 unrestricted carrier pins. The module Pmod counts only if it can serve as an accessible teaching port. The extended 61-signal example does not fit this nominal count |
| Cmod S7 | 32 digital I/Os on the DIP and separate Pmod resources | 32 DIP digital I/O plus eight Pmod signals give 40 nominal digital connections, below the illustrative 50-signal budget |
| Neso A7 and Skoll K7 | Multi-pin connectors, I/O power is determined by bank assignment | Integration with the carrier depends on the pinout table of the corresponding module |
| TE0873, Mars AX3, Mercury+ KX2, MitySOM | Specifications depend on revision and part number | Comparable values for available 3.3 V GPIOs across all variants have not been established |

## 4. Comparative Advantages and Limitations

Narvi S7. Pros: 130 I/O according to the manufacturer, published schematics and GPIO tables, integrated USB-JTAG interface and power supply circuits. Cons: the connector exposes banks operating at different voltages, including 1.5 V and 3.3 V in the documented V2.0 schematic. The module is relatively expensive and uses large multi-pin connectors.

TE0712-03-42I36-A. Pros: Artix-7 FPGA with 90 DSP48E1 blocks, 1,800 Kbit BRAM and XADC, 1 GB DDR3, Si5338 clock generator and three board-to-board connectors. Cons: I/O bank supplies must be provided by the carrier PCB. Connector routing is dense and the documentation must match the exact module assembly.

TEG2000-01-A1I-1A. Pros: GateMate A1 with an open-source HDL toolchain, four PLLs, 16 MB QSPI Flash, onboard regulators and compact board-to-board connectors. Cons: native FPGA I/O does not support direct 3.3 V operation. Only some module signals are level-shifted, so additional translators are necessary for two standard 3.3 V Pmods and the other peripherals.

Sechzig ML1. Pros: ECP5-45F FPGA, compact 60-pin edge connector, open design files and Yosys/nextpnr support. Cons: power and service connections occupy part of the 60 contacts, leaving fewer GPIOs than the connector pin count. The available peripheral signals are constrained by the edge connector.

Sechzig ML2. Pros: ECP5-45F FPGA, compact edge connection, published design files and an open-source HDL workflow. Cons: the connector has limited contacts for user signals and the peripheral mapping depends on the ML2 revision. Power and service contacts cannot be counted as GPIOs.

iCESugar-Pro. Pros: 106 exposed FPGA signal connections according to the module documentation, 32 MB SDRAM, 32 MB SPI Flash, onboard iCELink programmer, USB-C and an open-source HDL toolchain. Cons: The SO-DIMM 200 connector requires a compatible socket and suitable retention. The final pin mapping must respect reserved signals and the module's I/O banks.

SoldierCrab R3. Pros: ECP5-25F, compact M.2 E-key connection and published source materials. Cons: 47 GPIOs are fewer than the 50 independent signals in the base design budget. A different peripheral or video architecture could reduce this demand.

Tang Primer 20K Core. Pros: Gowin GW2A FPGA, DDR3, configuration Flash and an available development Dock. Cons: SO-DIMM 204 connection, different published counts of accessible signals and dependence on Gowin EDA for the documented development workflow.

Cmod A7-35T. Pros: Artix-7 FPGA, onboard USB-JTAG, QSPI Flash, clock source and readily accessible DIP and Pmod connections. Cons: fewer accessible signals than a dedicated high-pin-count SoM. Its breadboard-oriented form factor restricts connector placement on a custom educational carrier.

Cmod S7. Pros: Spartan-7 FPGA, USB-JTAG, configuration Flash and accessible DIP and Pmod connections. Cons: the 32 DIP digital I/O signals and additional Pmod connections impose a tighter peripheral budget. The module's prototyping format offers less freedom for carrier PCB integration.

Neso A7. Pros: Artix-7 XC7A100T, 140 published I/O signals, USB/JTAG programming and onboard support circuits. Cons: dimensions, cost and multi-pin header placement have to be accommodated on the carrier PCB.

Skoll K7. Pros: Kintex-7 XC7K70T, 150 published I/O signals, USB/JTAG programming and onboard support circuits. Cons: module dimensions, cost and connector layout increase the complexity of integrating an educational carrier PCB.

TE0873. Pros: board-to-board architecture and FPGA module infrastructure with onboard support components. Cons: the FPGA resources, exposed I/O and memory differ by part number. The listed family cannot be evaluated as a single fixed hardware configuration.

Mars AX3. Pros: Artix-7-based module family, SO-DIMM connection and configurable memory options. Cons: the exact FPGA, memory and exposed I/O count depend on the selected variant. The SO-DIMM carrier connection adds mechanical constraints.

Mercury+ KX2. Pros: Kintex-7-based module family, board-to-board connection and high I/O capacity in some variants. Cons: connector density, price and the exact available I/O depend on the module variant.

MitySOM Cyclone 10. Pros: Intel Cyclone 10 module variants with onboard memory and configuration support. Cons: LP and GX variants differ significantly, including FPGA resources, I/O counts and module connectors. The particular part number is needed for a direct comparison.

## 5. Cost and Availability

Prices and availability are historical observations from the project records and the original repository, not current quotations. Prices in different currencies or with different tax and delivery conditions cannot be directly compared. The 25.11.2026 Electromaker entry is retained from the original repository and has not been independently rechecked.

| Module | Price as of the observation date | Date | Source |
|---|---|---|---|
| iCESugar-Pro with Ext-Board | 60 USD plus 8 USD shipping to Czechia, VAT not verified | 10.11.2026 | [Tindie](https://www.tindie.com/products/johnnywu/icesugar-pro-fpga-development-board/) |
| SoldierCrab R3 | Price not listed, unavailable according to the original repository observation | 25.11.2026 | [Electromaker](https://www.electromaker.io/shop/product/extra-soldier-crab-r3-fpga-som-to-connect-with-tiliqua-and-use) |
| Sechzig ML1 | 129.95 EUR, backordered at observation | 22.11.2026 | [Machdyne ML1](https://machdyne.com/product/sechzig-ml1-compute-module/) |
| Sechzig ML2 | 139.95 EUR, backordered as of the date of observation | 22.11.2026 | [Machdyne ML2](https://machdyne.com/product/sechzig-ml2-compute-module/) |
| Narvi S7 | 199.99 USD, shipping and tax not verified | 22.11.2026 | [Numato](https://numato.com/product/narvi-spartan-7-fpga-module/) |
| TEG2000 | 75 GBP, listing for TEG2000-01-P001, assembly equivalence and taxes not confirmed | 22.11.2026 | [Sundance](https://store.sundance.com/fpga-modules/) |
| TE0712-03-42I36-A | No comparable price available as of the date of the study | 22.11.2026 | [Trenz TE0712](https://wiki.trenz-electronic.de/display/PD/TE0712+Resources) |
| SoldierCrab R3 | 129 USD module, 18 USD shipping, 30.87 USD VAT, total 177.87 USD to Czechia | 08.11.2026 | [Crowd Supply](https://www.crowdsupply.com/apfaudio/tiliqua) |
| Neso A7 | 329.99 USD, delivered cost unknown | 22.11.2026 | [Numato](https://numato.com/product/neso-artix-7-fpga-development-board) |
| Skoll K7 | 329.99 USD, delivered cost unknown | 22.11.2026 | [Numato](https://numato.com/product/skoll-xilinx-kintex-7-usb-ready-to-go-fpga-module) |
| Cmod A7-35T | 117.95 USD, 3 units listed, delivered cost unknown | 22.11.2026 | Jameco, part 2283879 |
| Cmod S7 | 2540 CZK, 685 units listed, seller and VAT basis require confirmation | 22.11.2026 | Historical project observation |
| Cmod S7, 410-376 | 2,311.74 CZK excluding VAT, 2,797.21 CZK including VAT, 673 units listed, manufacturer standard lead time 4 weeks, quantity 1 | 30.11.2026 | [DigiKey CZ, 1286-1205-ND](https://www.digikey.cz/en/products/detail/digilent-inc/410-376/9445911), student-provided listing |

The Cmod S7 observation from 30.11.2026 is the latest student-provided listing. The older observation is retained for traceability. Shipping and checkout total are not verified.

The total implementation cost must also include the carrier PCB, mating connectors, assembly, power circuits, level translators, expansion interfaces, video module and delivery. A module price alone is not a system cost.

## 6. Technical Documentation

| Module | Manual and Pinout | Schematic | Purchase Page |
|---|---|---|---|
| Narvi S7 | [Manual and Pinout](https://numato.com/docs/narvi-spartan-7-fpga-module/) | [Manufacturer's Documentation](https://numato.com/docs/narvi-spartan-7-fpga-module/) | [Numato](https://numato.com/product/narvi-spartan-7-fpga-module/) |
| TE0712-03-42I36-A | [TE0712 TRM](https://wiki.trenz-electronic.de/display/PD/TE0712+TRM) | [Schematic Rev. 03, Build 42I36-A](https://www.trenz-electronic.de/trenzdownloads/Trenz_Electronic/Modules_and_Module_Carriers/4x5/TE0712/REV03/Documents/SCH-TE0712-03-42I36-A.PDF) | [Trenz Catalog](https://wiki.trenz-electronic.de/display/PD/Current+Trenz+Electronic+Shop+Articles) |
| TEG2000-01-A1I-1A | [TEG2000 TRM](https://wiki.trenz-electronic.de/display/PD/TEG2000+TRM) | [Trenz Resources](https://wiki.trenz-electronic.de/display/PD/TEG2000+Resources) | [Trenz, exact part number](https://www.trenz-electronic.de/en/FPGA-module-with-GateMate-A1-from-Cologne-Chip-16-MByte-QSPI-Flash-4-x-5-cm/TEG2000-01-A1I-1A) |
| Sechzig ML1 and ML2 | [Project Documentation](https://github.com/machdyne/sechzig) | [KiCad, GitHub](https://github.com/machdyne/sechzig) | [ML1](https://machdyne.com/product/sechzig-ml1-compute-module/), [ML2](https://machdyne.com/product/sechzig-ml2-compute-module/) |
| iCESugar-Pro | [Description and pinout](https://github.com/wuxx/icesugar-pro) | [Project Schematics](https://github.com/wuxx/icesugar-pro) | [Tindie](https://www.tindie.com/products/johnnywu/icesugar-pro-fpga-development-board/) |
| SoldierCrab R3 | [Description and Pinout](https://github.com/apfaudio/soldiercrab) | [Project Schematics](https://github.com/apfaudio/soldiercrab) | [Electromaker](https://www.electromaker.io/shop/product/extra-soldier-crab-r3-fpga-som-to-connect-with-tiliqua-and-use) |
| Tang Primer 20K Core | [Sipeed Wiki](https://wiki.sipeed.com/hardware/en/tang/tang-primer-20k/primer-20k.html) | [Sipeed Wiki](https://wiki.sipeed.com/hardware/en/tang/tang-primer-20k/primer-20k.html) | [Sipeed](https://wiki.sipeed.com/hardware/en/tang/tang-primer-20k/primer-20k.html) |
| Cmod A7 | [Digilent Documentation](https://digilent.com/shop/cmod-a7-35t-breadboardable-artix-7-fpga-module/) | [Digilent Resource Center](https://digilent.com/reference/programmable-logic/cmod-a7/start) | [Digilent](https://digilent.com/shop/cmod-a7-35t-breadboardable-artix-7-fpga-module/) |
| Cmod S7 | [Digilent Documentation](https://digilent.com/shop/cmod-s7-breadboardable-spartan-7-fpga-module/) | [Digilent Resource Center](https://digilent.com/reference/programmable-logic/cmod-s7/start) | [Digilent](https://digilent.com/shop/cmod-s7-breadboardable-spartan-7-fpga-module/) |
| Neso A7 and Skoll K7 | [Numato Documentation](https://numato.com/docs/) | [Numato Documentation](https://numato.com/docs/) | [Neso](https://numato.com/product/neso-artix-7-fpga-development-board), [Skoll](https://numato.com/product/skoll-xilinx-kintex-7-usb-ready-to-go-fpga-module) |
| TE0873 | [Trenz Resources](https://wiki.trenz-electronic.de/display/PD/TE0873+Resources) | [Trenz Resources](https://wiki.trenz-electronic.de/display/PD/TE0873+Resources) | Exact part number not specified |
| Mars AX3 and Mercury+ KX2 | [Enclustra Modules](https://www.enclustra.com/en/products/fpga-modules/) | [Enclustra Documentation](https://www.enclustra.com/en/products/fpga-modules/) | Family page, not a specific part number |
| MitySOM Cyclone 10 | [Critical Link](https://www.criticallink.com/) | [Critical Link](https://www.criticallink.com/) | Exact part number not specified |


Additional primary references:

- [Narvi GPIO Easy Reference](https://numato.com/wp-content/uploads/2018/06/Narvi_GPIO_Easy_Reference1.pdf) and Narvi V2.0 schematic, used for connector and bank mapping.
- [Trenz assembly catalog](https://wiki.trenz-electronic.de/display/PD/Current+Trenz+Electronic+Shop+Articles), used to distinguish TE0712 assemblies.
- [Cmod A7 Reference Manual](https://digilent.com/reference/_media/reference/programmable-logic/cmod-a7/cmod_a7_rm.pdf), used to distinguish DIP signals from the module Pmod.
- [Digilent Pmod Interface Specification v1.2.0](https://digilent.com/reference/_media/reference/pmod/pmod-interface-specification-1_2_0.pdf).
- [TI TFP410 datasheet](https://www.ti.com/lit/ds/symlink/tfp410.pdf), [errata](https://www.ti.com/lit/er/sllz030a/sllz030a.pdf) and [design notes](https://www.ti.com/lit/an/slla135/slla135.pdf), reference documents for a possible external video transmitter.

## 7. Preliminary Interface Budget

The following example was used during the initial module comparison. It assumes a removable 12-bit DDR video transmitter and does not represent the current carrier board configuration.

| Interface | Base GPIO | Extended GPIO |
| --- | ---: | ---: |
| LEDs | 4 | 4 |
| Pushbuttons | 4 | 4 |
| Direct multiplexed seven-segment display with decimal points | 10 | 12 |
| Two available teaching Pmods | 16 | 16 |
| Video data, pixel clock, DE, HSYNC and VSYNC | 16 | 16 |
| Switches | 0 | 4 |
| UART | 0 | 2 |
| Buzzer | 0 | 1 |
| Optional video controls | 0 | 2 |
| Total | 50 | 61 |

The display and control counts are examples rather than fixed requirements. Configuration, system clock, power and ground, and any extra service connections must also be considered. The current design includes an onboard four-digit display with a central colon. Additional display modules may be connected through Pmod. Signals already counted within a Pmod allocation must not be added again.

Two video connection options were evaluated:

| Option | Connection for the removable video module | Teaching Pmods remaining available |
| --- | --- | --- |
| A | Two 8-signal Pmod connectors for the illustrative 16-line parallel video interface | At least two additional teaching Pmods |
| B | Dedicated video connector for the same illustrative parallel interface | At least two teaching Pmods |

Both options require electrical and timing verification. Standard Pmod connectors do not by themselves establish video signal integrity. TFP410 is a reference transmitter, not a selected component. FPGA-generated TMDS is also a possible technical alternative and would change the GPIO budget. The current design uses a removable 12-bit DVI module through two Pmod connectors. Video timing, power and electrical compatibility remain open.

## 8. Preliminary Module Shortlist

| Module | Research status | Remaining checks |
| --- | --- | --- |
| MuseLab iCESugar-Pro | Selected module for the custom carrier PCB | Physical module revision, mechanical compatibility and hardware validation pending |
| Numato Narvi S7, NLFX1007-MB | Previously considered SoM candidate | Confirm all required connector pins and banks, 3.3 V availability, carrier fit, power and video timing |
| Trenz TE0712-03-42I36-A | Reserve SoM candidate, examined assembly | Confirm procurement SKU, actual connected pins, carrier bank supplies and mating connectors |
| Trenz TEG2000 | Additional alternative | Confirm assembly code, bidirectional level translation, power, connector layout and timing |
| Remaining modules | Retained for comparison | Resolve module-specific GPIO, mechanics, toolchain and cost gaps before promotion |

Narvi S7, Gowin GW1N-9 and the discrete Lattice ECP5-25 were considered during the initial research. The MuseLab iCESugar-Pro module was subsequently selected for the custom carrier PCB. Its SO-DIMM connection requires mechanical verification.

The iCESugar-Pro module has been selected for the custom educational carrier. Connector mapping, power architecture, and GPIO allocation have been reviewed at the documentation and schematic levels. Physical compatibility, complete HDL implementation, video operation, and manufacturing cost remain subject to further verification.

The current implementation is described in [Educational FPGA Carrier Architecture](../architecture/carrier_architecture.md).

Related documentation: [FPGA device comparison](FPGA_comparison.md), [platform requirements](../requirements/README.md), [peripherals](../peripherals.md) and [architecture comparison](../architecture/architecture_comparison.md).
