# Technical Feasibility Analysis

Last updated: 22.12.2026

Research status: Initial technical evaluation completed. SoM architecture selected.

Subsequent engineering results and remaining implementation limitations are documented in [Engineering Verification](../../testing/engineering_verification.md).

This document summarizes the technical screening of FPGA devices and modules for a custom educational platform for BPC-DE1. The analysis considers laboratory exercises, group projects, modular peripherals and removable digital video output. Its purpose is to identify candidates for further design work and discussion with the supervisor, not to establish that a complete implementation has been verified.

## 1. Evaluation criteria

| Criterion | Evaluation method |
|---|---|
| FPGA resources | Compare logic resources, memory, DSP blocks, clock resources and configuration facilities using manufacturer documentation |
| Available I/O | Determine package pins or module signals that can be used after accounting for reserved and shared functions |
| Electrical compatibility | Check I/O standards, bank supply voltages and any required level translation |
| Teaching expansion | Preserve at least two usable teaching Pmod interfaces when the video module is attached |
| Digital video | Evaluate the electrical interface, clocking, timing and removable connector options |
| Mechanical design | Compare FPGA packages, module connectors, mounting and assembly requirements |
| Development tools | Evaluate synthesis, place and route, programming and compatibility with DE1 Verilog exercises |
| Cost and availability | Compare the total cost of the PCB, components, assembly and procurement rather than the FPGA price alone |

Manufacturer specifications establish device capabilities. They do not establish that the proposed PCB, signal allocation or video interface will operate correctly. Supplier observations are dated market information and require confirmation before purchasing.

## 2. GPIO feasibility model

A common example was used during the initial comparison of both board architectures. It assumes four LEDs, four pushbuttons, a directly multiplexed two-digit display, two teaching Pmods and an external transmitter with a 12-bit DDR video input. This example does not represent the current carrier configuration.

| Function | FPGA I/O |
|---|---:|
| LEDs | 4 |
| Pushbuttons | 4 |
| Two-digit seven-segment display including decimal points | 10 |
| Two teaching Pmods | 16 |
| Parallel video data | 12 |
| Pixel clock, DE, HSYNC and VSYNC | 4 |
| Total | 50 |

An extended example includes the following additional signals.

| Function | Additional FPGA I/O |
|---|---:|
| Two additional display digit selection lines | 2 |
| Switches | 4 |
| UART | 2 |
| Buzzer control | 1 |
| Optional video control signals | 2 |
| Additional I/O | 11 |
| Extended total | 61 |

These examples are not fixed peripheral requirements. They are logical signal budgets for the specified video approach. Clock inputs, configuration and programming pins must also be considered according to the selected device. Power and ground contacts are not counted as GPIO. External teaching peripherals connected to the allocated Pmods do not require a second allocation of the same signals. The required number of signals may change with the final peripheral inventory and video implementation.

## 3. Candidate screening

| Candidate | Documented I/O capacity | Main reason for further evaluation | Remaining limitation | Status |
|---|---|---|---|---|
| Gowin GW1N-LV9LQ144C6/I5 | Up to 121 user I/O in LQ144 | QFP package, on-chip configuration Flash and LVCMOS33 support | Complete pin assignment, bank configuration, video timing and reproducible toolchain | Proposed |
| Lattice LFE5U-25F-7TG144C | Up to 98 user I/O in TG144 | TQFP package and open-source FPGA development flow | Configuration circuitry, complete pin assignment and video timing | Proposed |
| Numato Narvi S7 (NLFX1007-MB) | 130 advertised module I/O | Assembled Spartan-7 module with support circuitry and documented connectors | Actual accessible 3.3 V signals, carrier design, toolchain and supervisor acceptance | Proposed |
| Trenz TE0712 | Variant-dependent module I/O | Documented Artix-7 module with integrated support circuitry | Exact ordering variant, bank supplies, connector mapping and carrier design | Reserve |
| Cologne Chip GateMate A1/A2 | Up to 162 chip-level GPIO in FBGA324 | Large nominal I/O capacity and open-source development tools | BGA assembly and level translation for 3.3 V teaching peripherals | Alternative |
| Trenz TEG2000 | 116 native-bank GPIO and six level-shifted 3.3 V signals in the module-family documentation | Assembled GateMate module with documented interfaces | Assembly-specific signal mapping, level translation and carrier design | Alternative |

These candidates formed the initial shortlist for discussion. The reserve and additional alternatives remain documented for comparison. The I/O figures in this table describe different categories of resources and cannot be treated as directly interchangeable counts of usable 3.3 V GPIO.

### 3.1. Discrete FPGA candidates

The Gowin GW1N-9 in LQ144 has four I/O banks and supports LVCMOS33 subject to the bank configuration and device restrictions. The UG114 package pinout is available for checking individual pin functions. A complete assignment of the 50 or 61 signals has not yet been verified.

The ECP5-25 in TG144 provides 98 user I/O according to the manufacturer package documentation. Configuration-related pins, clock-capable pins and bank voltage restrictions must be considered before allocating peripherals. An earlier pin allocation was based on a direct TMDS concept and cannot establish feasibility of the parallel video example used here.

Both candidates have sufficient nominal I/O capacity to justify further analysis. This does not guarantee that all required signals can be assigned simultaneously with suitable electrical and timing characteristics.

### 3.2. FPGA module candidates

For Narvi S7, the available V2.0 schematic identifies banks 14, 15, 16 and 35 with a 3.3 V VCCO supply and bank 34 with a 1.5 V supply. The actual module revision and the connector-to-ball mapping must be checked before using these values for a carrier design.

A preliminary grouping of 50 distinct P4 connector positions has been proposed for Narvi. The grouping includes the two teaching Pmods, parallel video and basic peripherals. It has not been fully verified against the FPGA package, bank voltages, special pin functions or timing. It is not a final constraints file.

For TE0712, the examined assembly documentation corresponds to TE0712-03-42I36-A with an XC7A35T-2FGG484I FPGA. The available signals and externally supplied bank voltages must be evaluated using this assembly rather than generic family specifications. This assembly has not been selected for purchase.

For TEG2000, the examined schematic assembly is TEG2000-01-A1I-1A. Its native bank supply domains are specified as 1.1 to 2.7 V in the module schematic. Native GPIO must not be assumed to provide direct compatibility with standard 3.3 V Pmods. Level translation and its effect on bidirectional operation and timing require further design work.

The MuseLab iCESugar-Pro module with a Lattice ECP5 FPGA was subsequently selected for the custom carrier PCB. Its SO-DIMM pin mapping, power connections and mechanical compatibility still require verification.

## 4. Removable video interface

The platform requires removable HDMI-compatible video output. Two connector options were evaluated during the initial research.

| Connection option | Video signals in the 12-bit DDR example | Teaching Pmods remaining | Total Pmod connectors in this example |
|---|---:|---|---:|
| Two Pmod connectors for the video module | 16 | At least 2 | At least 4 |
| Dedicated video connector | 16 | At least 2 | At least 2 |

The current design uses two Pmod connectors for the removable 12-bit DVI module. The exact transmitter configuration and video timing still require verification. The standard Pmod specification alone does not demonstrate that a particular video implementation meets its electrical and timing requirements.

### 4.1. External digital video transmitter

The Texas Instruments TFP410 is a reference candidate for a removable DVI/TMDS transmitter with an HDMI video-only application. According to datasheet SLDS145D, it supports a 12-bit dual-edge input and a 24-bit single-edge input. The specified pixel clock range is 25 to 165 MHz and the recommended chip supply range is 3.0 to 3.6 V.

In the 12-bit dual-edge example, the FPGA provides 12 data signals, pixel clock, data enable and horizontal and vertical synchronization. Additional control, supply and ground contacts may be necessary. The datasheet gives minimum input setup and hold times of 0.9 ns and 1.0 ns respectively under the relevant uncompensated test conditions. FPGA output timing, clock phase, input thresholds, VREF and board routing must be evaluated for the intended configuration.

The TFP410 supports DVI video and a video-only HDMI application. It does not establish support for HDMI audio or compliance of the complete educational platform. The transmitter remains a candidate and the final video mode is open.

### 4.2. FPGA-generated video

Generating TMDS signals in the FPGA is another possible implementation. It requires separate analysis of differential output standards, serialization, clock resources, achievable timing and the physical connection to the removable video module. The 50 and 61 I/O examples cannot be transferred directly to this approach.

For either generation method, the video path requires consideration of DDC/EDID, HPD, HDMI 5 V, ESD protection, return paths and signal integrity. A suitable implementation must be established before the schematic and connector pinout are finalized.

## 5. Verification before hardware design

| Verification task | Current status |
|---|---|
| Manufacturer documentation for the proposed candidates | Collected for preliminary evaluation |
| Complete package or connector pin assignment | Open |
| Simultaneous availability of required signals and compatible bank voltages | Open |
| Video connection and generation method | Dual-Pmod DVI interface selected, electrical verification open |
| Video timing and electrical validation | Open |
| Carrier connector and mechanical design | SO-DIMM interface selected, mating socket verification open |
| Reproducible synthesis, place and route, and programming | Open for the final target |
| Complete board cost, assembly quotation and procurement | Open |
| Supervisor review and final architecture selection | SoM architecture selected, detailed design verification ongoing |

The first detailed design task after the architecture discussion is to prepare a pin-level table with the FPGA pin or module contact, bank, supply voltage, signal function and configuration or clock restrictions. A suitable constraints file and timing analysis can then be developed. The semester deliverable is the hardware design. No manufactured PCB or hardware test result is claimed in this document.

## 6. Preliminary conclusion

The collected documentation supported the comparison of two implementation architectures: a discrete FPGA on a custom educational PCB and an FPGA SoM on a custom carrier. Following the evaluation and supervisor consultation, the MuseLab iCESugar-Pro module was selected for the current design. Preliminary carrier schematics have been developed in KiCad. Electrical compatibility, pin assignments, video timing and PCB layout still require verification. Complete development boards are used only as reference designs.

## 7. Technical sources

| Subject | Manufacturer documentation |
|---|---|
| Gowin GW1N-9 | [GW1N product documentation](https://www.gowinsemi.com/en/product/littlebee_fpga/). DS100-3.3.4E, 13.11.2026, UG103-2.9.7E, 22.09.2026, [UG114 pinout](../datasheets/UG114E.pdf), Rev. 1.9E, 30.04.2025 |
| Lattice ECP5 | [ECP5 technical documentation](https://www.latticesemi.com/Products/FPGAandCPLD/ECP5). FPGA-SC-02033 Rev. 2.0, FPGA-TN-02039 Rev. 2.3, FPGA-TN-02032 Rev. 1.4, FPGA-TN-02035 Rev. 1.3 |
| Narvi S7 | [Numato Narvi user guide](https://numato.com/docs/narvi-spartan-7-fpga-module/), Narvi GPIO Easy Reference and V2.0 schematic |
| TE0712 | [Trenz TE0712 resources](https://wiki.trenz-electronic.de/display/PD/TE0712+Resources), TRM-TE0712-03 and SCH-TE0712-03-42I36-A |
| TEG2000 | [Trenz TEG2000 technical reference](https://wiki.trenz-electronic.de/display/PD/TEG2000+TRM), SCH-TEG2000-01-A1I-1A |
| GateMate | [Cologne Chip GateMate documentation](https://www.colognechip.com/programmable-logic/gatemate/), DS1001 and device-specific pin lists |
| TFP410 | [Datasheet SLDS145D](https://www.ti.com/lit/ds/symlink/tfp410.pdf), [errata SLLZ030A](https://www.ti.com/lit/er/sllz030a/sllz030a.pdf), [layout notes SLLA135](https://www.ti.com/lit/an/slla135/slla135.pdf) |
| Pmod | [Digilent Pmod Interface Specification 1.2.0](https://digilent.com/reference/_media/reference/pmod/pmod-interface-specification-1_2_0.pdf) |

Related project documentation: [Architecture comparison](architecture_comparison.md), [FPGA comparison](../references/FPGA_comparison.md), [FPGA module comparison](../references/FPGA_modules_comparison.md), [peripheral requirements](../peripherals.md) and [platform requirements](../requirements/README.md).
