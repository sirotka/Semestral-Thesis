# DE1 Hardware Peripheral Requirements

Project: FPGA Development Platform for Digital Systems Education (VUT FEKT)

Last updated: 30 November 2026

Status: Preliminary peripheral configuration

The main PCB is intended to provide basic peripherals for BPC-DE1 laboratory exercises. Additional peripherals can be connected through removable modules for more complex exercises and group projects. The final configuration depends on the selected FPGA, available I/O and hardware architecture.

## 1. Onboard Inventory

| Peripheral | Proposed quantity | Usage in DE1 | FPGA I/O | Status |
|---|---|---|---:|---|
| Standard LEDs | Approximately 4 | Logic exercises, counters, PWM | 4 | Confirmed direction |
| Pushbuttons | 4 or 5 | Counters, debouncing, group projects | 4 or 5 | Onboard confirmed, quantity open |
| Slide switches | 4 | Logic exercises, comparator, Digital Safe | 4 | Proposed, location open |
| RGB LED | 1 | Additional colour and PWM exercises | 3 | Suggested |
| Seven-segment display | 2 digits | Decoder, counter, multiplexing | 10 | Proposed for GPIO comparison only |
| Buzzer | 1 | Alarm Clock | 1 | Suggested, with physical disconnect |

The GPIO counts assume direct FPGA control. The two-digit display uses eight shared segment lines, including the decimal point, and two digit selection lines. Current limiting and suitable display drivers must be included in the electrical design. The onboard display is not a confirmed requirement.

## 2. External Peripherals and Expansion

| Peripheral or interface | Intended configuration | Signal lines | Status |
|---|---|---|---|
| LED expansion | Additional LED channels through Pmod, up to 12 with four onboard LEDs | 12 for direct control | External expansion confirmed, module selection open |
| Seven-segment display | Approximately four digits per external module, preferably with decimal points and a central colon | Depends on display and driver | Recommended, final configuration open |
| HC-SR04 ultrasonic sensor | External Pmod adapter | 2: Trigger and Echo | External connection confirmed, adapter design open |
| Teaching Pmod connectors | At least 2 independent interfaces | 8 per standard 12-pin connector | Minimum confirmed, higher count proposed |
| HDMI-compatible video | Removable video module via Pmod or a dedicated connector | 16 in the illustrative 12-bit DDR configuration | Function confirmed, implementation open |
| Additional GPIO | Breakout of practically accessible unused FPGA I/O | Depends on FPGA and bank allocation | Supervisor direction |
| Logic analyzer connection | Test points or signal header | Depends on selected signals | To be evaluated |

A standard 12-pin Pmod connector provides eight signal contacts, two supply contacts and two ground contacts. Two teaching Pmods provide 16 signal lines. With four onboard LEDs, two Pmods can provide the remaining 12 independently controlled LED channels for the PWM Breathing LED project. This assumes suitable directly controlled LED modules.

The seven-segment expansion should also support projects requiring eight digits, potentially using multiple modules. The interface must allow students to implement display multiplexing where required by the laboratory exercise. An external display driver must not replace the intended HDL exercise without an appropriate teaching alternative.

The HC-SR04 requires two signal lines from a Pmod interface. For a typical 5 V-powered sensor, the adapter must provide a suitable supply and protect the FPGA input from the Echo voltage. The exact sensor variant and level adaptation circuit remain to be verified.

### Removable Digital Video Module

Two connection options are under consideration.

| Option | Connection | Teaching Pmod availability |
|---|---|---|
| A | Two 8-signal Pmod connectors for the illustrative 12-bit DDR transmitter interface | At least four Pmod connectors in total to leave two available for teaching |
| B | Dedicated video connector | At least two teaching Pmod connectors independent of video |

The 12-bit DDR example uses 12 data lines, pixel clock, DE, HSYNC and VSYNC. Power, ground and any additional control connections must also be considered. The TI TFP410 is a reference candidate for DVI-compatible video through an HDMI connector. Direct generation of TMDS signals by the FPGA remains an alternative to an external transmitter and would require a separate electrical and timing assessment.

Neither connection option nor transmitter has been selected. The final configuration will be discussed with the supervisor. Video timing, electrical compatibility, connector suitability, DDC, HPD, HDMI 5 V and signal integrity require further verification. A standard Pmod connector is not by itself evidence of high-speed video compatibility.

## 3. Preliminary GPIO Budget

The following configuration is used to compare FPGA and SoM candidates on the same basis. It is not the final peripheral inventory or a physical pin assignment.

| Interface | FPGA I/O |
|---|---:|
| 4 standard LEDs | 4 |
| 4 pushbuttons | 4 |
| 2-digit multiplexed seven-segment display | 10 |
| 2 teaching Pmods | 16 |
| Illustrative 12-bit DDR video interface | 16 |
| Total | 50 |

The 50-I/O example applies to either connection option when the same 16-signal parallel video interface is used. In option A, the video signals occupy two additional Pmod connectors and are counted only once. Other video implementations may require a different number of I/O.

An extended comparison scenario uses 61 I/O by adding two digit selection lines, four switches, two UART lines, one buzzer control line and two optional video control lines. An RGB LED, if included, requires three additional directly controlled lines.

The LED expansion and HC-SR04 signals are allocated within the Pmod interface budget and must not be counted again. Different laboratory exercises and group projects may use different modules on the same connectors. The final allocation must account for configuration pins, programming, clocks, voltage banks and any shared functions.

Power supply rails, external module current requirements and protection circuits must be evaluated separately from the GPIO budget. External power input and measurement access are also under consideration.

## 4. Laboratory Exercises

The following inventory retains the preliminary mapping of the DE1 laboratory exercises. Exact exercise requirements and numbering should be checked against the relevant course repository before final hardware validation.

| Lab | Topic | Peripherals |
|---|---|---|
| Lab 1 | Logic Gates | Switches, LEDs |
| Lab 2 | Binary Comparator | Switches, LEDs |
| Lab 3 | Seven-Segment Decoder | Seven-segment display, switches |
| Lab 4 | Binary Counter | Clock, LEDs, seven-segment display, buttons |
| Lab 5 | Display Multiplexing | Multi-digit seven-segment display, clock |
| Lab 6 | Button Debouncing | Buttons, clock, LEDs or display |
| Lab 7 | UART Transmitter | UART TX, clock, PC receiver |

## 5. Verilog Group Projects 2026

| Project | Required peripherals | Proposed platform support |
|---|---|---|
| 1. PWM Breathing LED | 16 LEDs, 1 switch | Onboard LEDs and external LED expansion, switch input |
| 2. Digital Stopwatch (Lap) | 8-digit seven-segment display, buttons | Display expansion and onboard buttons |
| 3. Digital Safe | Switches, seven-segment display, buttons | Switch inputs, display module and onboard buttons |
| 4. Seven-Segment Snake | 8-digit seven-segment display, buttons | Display expansion and onboard buttons |
| 5. Alarm Clock | Seven-segment display, buttons, buzzer | Display module, onboard buttons and buzzer interface |
| 6. Ultrasound HC-SR04 | HC-SR04 via Pmod, seven-segment display | Sensor adapter and display module |

This mapping describes the intended coverage of the available project assignments. It does not establish that the proposed hardware can already support every project. Exact module combinations, connector availability and electrical compatibility still need to be verified. The platform is not limited to these six projects.

## 6. Sources

- [DE1 Verilog laboratory repository](https://github.com/tomas-fryza/verilog-examples)
- [DE1 VHDL laboratory repository](https://github.com/tomas-fryza/vhdl-examples)
- Verilog group project assignments for the 2025/26 academic year.
- Supervisor feedback recorded through 22 November 2026.
- [Pmod Interface Specification 1.2.0](https://digilent.com/reference/_media/reference/pmod/pmod-interface-specification-1_2_0.pdf)
- [TI TFP410 datasheet, SLDS145D](https://www.ti.com/lit/ds/symlink/tfp410.pdf)
- [Platform Requirements](requirements/README.md)
- [Architecture Comparison](architecture/architecture_comparison.md)
