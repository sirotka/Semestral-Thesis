# Comparison of Individual FPGA Chips

Last updated: 22.12.2026

This comparison covers individual FPGA chips for a custom educational PCB for BPC-DE1. The main criteria are logic resources, memory, clocking, usable I/O, configuration, toolchain, assembly complexity and cost. FPGA modules are compared separately in [FPGA module comparison](FPGA_modules_comparison.md).

The comparison distinguishes dedicated hardware blocks from functions implemented in programmable logic. The current design uses the Lattice ECP5 FPGA on the MuseLab iCESugar-Pro module.

## 1. Logic, Memory, Arithmetic and I/O Resources

| Manufacturer / Part Number | Logic Resources | Flip-Flops (FF) | Internal RAM | DSP / Hardware Arithmetic | Max. User I/O per Package | Package |
|---|---:|---:|---| ---|---:|---|
| Lattice [LFE5U-25F-7TG144C](https://www.digikey.cz/cs/products/detail/lattice-semiconductor-corporation/LFE5U-25F-7TG144C/18137321) | ≈24K LUT4 | Not independently verified | 1,008 Kbit EBR | 28 × 18×18 | 98 | TQFP144 |
| Lattice [LFE5U-12F-6TG144C](https://www.latticesemi.com/Products/FPGAandCPLD/ECP5) | ≈12K LUT4 | Not independently verified | 576 Kbit EBR | 28 × 18×18 | 98 | TQFP144 |
| Lattice [LFE5U-25F-6BG256C](https://www.digikey.cz/cs/products/detail/lattice-semiconductor-corporation/LFE5U-25F-6BG256C/9553918) | ≈24K LUT4 | Not independently verified | 1,008 Kbit EBR | 28 × 18×18 | 197 (package value) | CABGA256 |
| Lattice [ICE40UP5K-SG48I](https://www.digikey.cz/cs/products/detail/lattice-semiconductor-corporation/ICE40UP5K-SG48I/7785190) | 5,280 LUT4 | 5,280 logic-cell FFs | 120 Kbit EBR + 1,024 Kbit SPRAM | 8 × MAC16 | 39 | QFN48 |
| Lattice [ICE40HX8K-CT256](https://www.digikey.cz/cs/products/detail/lattice-semiconductor-corporation/ICE40HX8K-CT256/3083585) | 7,680 logic cells | 7,680 logic-cell FFs | 128 Kbit EBR | no integrated MAC16/DSP18 | 206 (conservative user I/O count, see note) | caBGA256 |
| AMD [XC7A35T-1CPG236C](https://www.digikey.cz/en/products/detail/amd/XC7A35T-1CPG236C/5039071) | 33,280 logic cells / 20,800 LUT6 / 5,200 slices | 41,600 | 1,800 Kbit BRAM | 90 DSP48E1 | 106 | CPG236 BGA |
| Gowin [GW1N-LV9LQ144C6/I5](https://cz.mouser.com/cs/ProductDetail/GOWIN-Semiconductor/GW1N-LV9LQ144C6-I5?qs=wnTfsH77Xs6N%2FyGezJZrJQ%3D%3D) | 8,640 LUT4 | 6,480 | 468 Kbit BSRAM + 608 Kbit User Flash (not RAM) | 20 × 18×18 | 121 | LQFP144 |
| Cologne Chip [CCGM1A1-BGA324](https://www.digikey.cz/cs/products/detail/cologne-chip/CCGM1A1-BGA324/16087879) | 20,480 CPE | 40,960 registers | 1,280 Kbit | shared resources, not equivalent to DSP48 | 162 | FBGA324 |
| Cologne Chip [CCGM1A2-BGA324](https://www.digikey.cz/en/products/detail/cologne-chip/CCGM1A2-BGA324/29722451) | 40,960 CPE | 81,920 registers | 2,560 Kbit | shared resources, not equivalent to DSP48 | 162 | FBGA324 |
| Intel/Altera [EP4CE6E22I7N](https://www.digikey.cz/cs/products/detail/altera/EP4CE6E22I7N/2295894) | 6,272 LE | Not separately verified | 270 Kbit (M9K) | 15 × 18×18 | 91 | EQFP144 E22 |

The logic cell, LUT, slice, LE and CPE counts are not directly equivalent. The I/O counts are package-level figures and do not account for every reserved pin, bank voltage or clocking requirement. The HX8K CT256 count of 206 is retained for screening because Lattice documentation uses different total and dedicated I/O conventions. The exact pin map must be checked before design.

## 2. Integrated Functional Blocks and Hardware Peripherals

| FPGA / Family | Clock Management | On-chip Oscillator | Hard I²C / SPI / UART | Hardware PWM / RGB LED | DSP / BRAM | Differential I/O and SERDES | Configuration / Special Features |
|---|---|---|---|---|---|---|---|
| ECP5-12 / ECP5-25 | 2 PLLs, global clock network, DDR I/O primitives | External system clock planned. Internal clock resources require separate verification | No confirmed dedicated user I²C/SPI/UART controllers, soft HDL/IP available | LED PWM implemented in LUT/FF, no hard RGB driver specified | 28 multipliers, EBR | High-speed I/O with DDR, LFE5U without SERDES, unlike some LFE5UM/UM5G models | sysCONFIG, external SPI/QSPI Flash, JTAG |
| iCE40UP5K | 1 PLL | Integrated HF/LF oscillator resources | 2 hard I²C + 2 hard SPI, UART soft IP | Hard PWM and LED driver resources, pin assignments depend on the package | 8 MAC16, EBR + SPRAM | LVDS/pseudo-differential capabilities depend on the package, hard SERDES for HDMI is not specified | NVCM/external configuration available within the family, verify specific boot mode |
| iCE40HX8K | 2 PLLs and global clock network | No UP5K-style oscillator confirmed | I²C/SPI/UART are primarily soft logic, do not port the UP5K hard blocks | PWM / RGB via HDL | 128 Kbit EBR, no hard MAC16 | DDR and differential I/O subject to device and package limits, no hard SERDES | SPI configuration / NVCM (boot mode to be verified) |
| AMD Artix-7 35T | 5 CMTs, each with one MMCM and one PLL, plus global clock buffers | Typically an external clock source for the board | UART/I²C/SPI available via HDL/IP, not dedicated MCU peripherals | PWM/LED typically soft HDL | 90 DSP48E1, 1,800 Kbit BRAM | SelectIO/ISERDES/OSERDES. XC7A35T CPG236 exposes 2 GTP channels (DS180, Table 5) | XADC, PCIe hard block, external configuration Flash, JTAG |
| Gowin GW1N-9 | 2 PLLs, global clock network | on-chip oscillator (OSC) | Custom I²C/SPI/UART IP can be implemented in the fabric. I²C configuration mode is not the same as a hard I²C user controller | LED/PWM via HDL/IP, no dedicated hard RGB LED driver specified for GW1N-9 | 20 × 18 × 18, 26 BSRAM, 608 Kbit User Flash | DDR/LVDS/MIPI capabilities depend on the banks, hard MIPI RX for GW1N-9: 0 according to the manufacturer table | On-chip configuration Flash, JTAG, GowinCONFIG options |
| GateMate A1/A2 | 4/8 PLLs, respectively | External clock and dedicated clock resources (see DS1001) | UART/I²C/SPI via HDL/soft IP. On-chip hard controllers not confirmed | PWM/LED via HDL | 1,280/2,560 Kbit RAM, arithmetic from CPE | 1 SerDes channel (A1), 2 (A2). HDMI compatibility is not established | SPI Flash/JTAG, Nominal GPIO supply 1.2 to 2.5 V |
| Intel Cyclone IV E EP4CE6 | 2 PLLs, global clocking | No confirmed on-chip oscillator as a substitute for an external clock source | Custom UART/I²C/SPI soft IP / FPGA fabric | PWM/LED via HDL | 15 multipliers, M9K RAM | LVDS via I/O pins. Cyclone IV E lacks an on-chip high-speed transceiver | JTAG, external configuration memory |

## 3. Configuration and Programming

| Candidate | Configuration Memory | Programming and Debugging | Suitable HDL Workflow | Implications for Custom PCB |
|---|---|---|---|---|
| ECP5-12 / ECP5-25 | External SPI Flash, volatile SRAM | JTAG, openFPGALoader (compatible cable required) | Verilog with Yosys, nextpnr-ecp5 and Project Trellis. VHDL needs an additional compatible frontend | Clock, Flash, reset, JTAG, and power are designed separately |
| iCE40 UP5K | NVCM / SPI boot depending on configuration | iceprog / programmer | Yosys/nextpnr-ice40/IceStorm | QFN48 packaging, hard I²C/SPI save fabric, but few GPIOs |
| iCE40 HX8K | SPI Flash or NVCM, depending on boot mode | SPI programming with iceprog and a compatible interface | Yosys/nextpnr-ice40/IceStorm | BGA-256, high assembly complexity |
| Artix-7 | External QSPI configuration | JTAG | Vivado (XDC) | BGA power, configuration, XDC, and assembly |
| GW1N-9 | On-chip Flash (configuration) | JTAG / Gowin programmer | Gowin EDA, with open-source Apicula/nextpnr support to be checked for the exact target | LQFP144, fewer Flash components, but clock/VCCIO and boot sequence must be designed |
| GateMate A1/A2 | External Flash | JTAG, openFPGALoader with a compatible interface | Yosys/nextpnr target-version specific | BGA324, level shifters for Pmod |
| Cyclone IV E | External EPCS/EPCQ configuration | JTAG | Quartus | Design configuration and power supply according to the handbook |

## 4. Quantitative Assessment of Applicability to DE1

The following example was used to estimate the number of FPGA signals during the initial comparison. It does not represent the current carrier board configuration.

| Function | Example I/O count |
|---|---:|
| Onboard LEDs | 4 |
| Pushbuttons | 4 |
| Two-digit multiplexed display with decimal points | 10 |
| Two available educational Pmods | 16 |
| External 12-bit DDR video transmitter (data, pixel clock, DE, HSYNC, VSYNC) | 16 |
| Total | 50 |

An extended example with two additional digit selects, four switches, two UART signals, one buzzer signal and two optional video controls uses 61 I/O. The current design uses an onboard four-digit display with a central colon.

The initial comparison considered two additional Pmod ports or a dedicated video connector for the removable video module. The current design uses two Pmod connectors for the removable 12-bit DVI module. Direct FPGA-generated TMDS was also considered as an alternative. The exact transmitter configuration and video timing still require verification. Two educational Pmods must remain available when the video module is attached.

The table below compares nominal package I/O against the 50-signal example. It does not prove that the signals can be assigned simultaneously or that the selected I/O standards and video timing are supported.

| FPGA | Pin capacity relative to 50 GPIO | Technical limit for DE1 |
| ---|---|---|
| ECP5-12 / ECP5-25 TG144 | 98 > 50 | configuration/clock pins and VCCIO banks, separate Flash circuits |
| ECP5-25 BG256 | 197 > 50 | BGA assembly and verification of valid pin sites |
| iCE40UP5K SG48 | 39 < 50 | Local peripherals must be reduced, signals multiplexed, or external drivers used |
| iCE40HX8K CT256 | 206 > 50 | BGA assembly, bank mapping |
| Artix-7 XC7A35T CPG236 | 106 > 50 | BGA + vendor flow + clock/DDR routing |
| Gowin GW1N-9 LQ144 | 121 > 50 | special/config pins, LVCMOS33 banks, video timing |
| GateMate A1/A2 | 162 > 50 | I/O ≤2.5 V and general-purpose level shifting |
| Cyclone IV E E22 | 91 > 50 | precise package placement, power, and toolchain |

## 5. Manufacturing Complexity and Cost

Prices are historical observations from 21.11.2026 to 22.11.2026. They are not current quotations. VAT, stock, delivery to Czechia and total assembled board cost must be checked before procurement.

| Item | Historical Price per Chip | Date and Seller | Additional Board Costs |
|---|---:|---|---|
| LFE5U-25F-7TG144C | 482.44 CZK excluding VAT | 21.11.2026 to 22.11.2026, DigiKey CZ | external Flash, multiple power rails, JTAG/USB, oscillator, assembly |
| LFE5U-12F-6TG144C | 337.47 CZK (tax base to be confirmed) | 21.11.2026 to 22.11.2026, market research | similar ECP5 circuit blocks |
| GW1N-LV9LQ144C6/I5 | 752.34 CZK (tax base to be confirmed) | 21.11.2026 to 22.11.2026, Mouser CZ | integrated configuration Flash, but not a complete BOM |
| EP4CE6E22I7N | 507.56 CZK (tax base to be confirmed) | 21.11.2026 to 22.11.2026, market research | external Flash, rails, PCB |
| GateMate A1/A2 | No comparable confirmed price available | Not specified | BGA, Pmod translators, assembly |

## 6. Comparative Advantages and Limitations

ECP5-25 TG144. Pros: ample GPIO, BRAM/DSP/PLL, widely used open-source flow, QFP package with accessible leads. Cons: full FPGA power/config/clock/JTAG design, with risks associated with DDR video and bank assignment. The LFE5U devices do not include hard SERDES.

GW1N-9 LQ144 has 121 maximum user I/O, two PLLs, an oscillator, 20 multipliers and on-chip configuration Flash. The QFP package simplifies assembly compared with a BGA package. The bank allocation, configuration and exact HDL workflow still need verification. User I2C and SPI controllers are not confirmed as hard IP.

iCE40UP5K SG48. Pros: 2 hard I²C, 2 hard SPI, oscillator, LED/PWM, and 8 MAC16, which are useful for small educational and standalone projects. Cons: 39 package I/O, fewer than the 50 I/O required in the proposed scenario. The peripheral layout would need to change or this package would need to be excluded.

Artix-7 35T. Pros: 90 DSP48E1s, advanced clock management, BRAM, XADC, Vivado, and tutorial examples. Cons: BGA, vendor-specific toolchain, verification of bank-dependent voltages and the video path.

GateMate A1/A2. Pros: plenty of GPIO, 4/8 PLLs, open-source tools, and documentation. Cons: BGA, voltage translation for 3.3 V Pmods, and an unverified HDMI path.

Cyclone IV E. Pros: 2 PLLs, multipliers, M9K BRAM, Quartus documentation. Cons: external configuration, less suitable for a fully open toolchain flow, package-specific limitations.

## 7. Preliminary Selection

The proposed discrete FPGA shortlist includes the Gowin GW1N-LV9LQ144C6/I5 and Lattice LFE5U-25F-7TG144C. Both have QFP packages and nominal I/O capacity above the preliminary budget. Their complete pin assignments, supply design, programming interfaces and video timing still require verification. GateMate A1 and A2 remain alternatives, with additional level shifting and BGA assembly requirements. Other devices remain part of the comparison and have not been ruled out solely on price.

The discrete FPGA approach was compared with the SoM and custom carrier approach. The MuseLab iCESugar-Pro module was selected for the current design. See [architecture comparison](../architecture/architecture_comparison.md). Individual carrier components still require verification before purchase.

## 8. Manufacturer Documentation

| Manufacturer | Document or resource | Use in this comparison |
|---|---|---|
| Lattice | [ECP5 and ECP5-5G family documentation](https://www.latticesemi.com/Products/FPGAandCPLD/ECP5), FPGA-DS-02012 and FPGA-SC-02033 | Logic, memory, multipliers, package I/O and pin functions |
| Lattice | [iCE40 UltraPlus family documentation](https://www.latticesemi.com/en/Products/FPGAandCPLD/iCE40UltraPlus), FPGA-DS-02008 | UP5K resources and hard peripheral blocks |
| Lattice | [iCE40 LP/HX family documentation](https://www.latticesemi.com/en/Products/FPGAandCPLD/iCE40) | HX8K logic, memory, clocking and package information |
| AMD | [7 Series FPGAs Data Sheet: Overview, DS180 v2.6.1](https://docs.amd.com/api/khub/documents/2LByHkO~nSZXcei2D55fTg/content), 08.09.2020, Tables 4 and 5 | XC7A35T resources, package I/O and GTP channels |
| Gowin | [GW1N series product documentation](https://www.gowinsemi.com/en/product/littlebee_fpga/), [DS100-3.3.4E](../datasheets/DS100E-3364107.pdf), [UG114E](../datasheets/UG114E.pdf) | GW1N-9 resources, configuration and LQ144 pinout |
| Cologne Chip | [GateMate product table](https://www.colognechip.com/programmable-logic/gatemate/gatemate-product-table/), DS1001 | A1/A2 logic, RAM, PLLs, SerDes and I/O limitations |
| Altera | [EP4CE6E22I7N product page](https://www.altera.com/products/fpga/cyclone/iv/e/ep4ce6-e22/EP4CE6E22I7N), [Cyclone IV Device Handbook](https://cdrdv2-public.intel.com/653974/cyclone4-handbook.pdf) | Cyclone IV E resources and configuration |

Manufacturer specifications support the component-level comparison. A complete electrical design, constraint file and timing result have not been verified for any candidate. The original supplier links in Section 1 are sourcing references rather than primary electrical specifications.
