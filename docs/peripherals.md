# DE1 Hardware Peripheral Requirements

Project: FPGA Development Platform for Digital Systems Education (VUT FEKT)

Last updated: 22.12.2026

Status: Preliminary schematics developed. Component verification in progress.

The main PCB is intended to provide basic peripherals for BPC-DE1 laboratory exercises. Additional peripherals can be connected through removable modules for more complex exercises and group projects. The current design uses the MuseLab iCESugar-Pro module with a custom carrier PCB. Final pin assignments and electrical compatibility still require verification.

## 1. Onboard Inventory

| Peripheral | Proposed quantity | Usage in DE1 | FPGA I/O | Status |
|---|---|---|---:|---|
| Standard LEDs | 8 | Logic exercises, counters, PWM | 8 | Schematic developed |
| Pushbuttons | 5 | Counters, debouncing, group projects | 5 | Schematic developed |
| Slide switches | 8 | Logic exercises, comparator, Digital Safe | 8 | Schematic developed |
| RGB LED | 1 | Additional colour and PWM exercises | 3 | Circuit in progress |
| Seven-segment display | 4 digits with central colon | Decoder, counter, multiplexing | 13 | Preliminary schematic |
| Buzzer | 1 | Alarm Clock | 1 | Circuit in progress |

The GPIO counts are preliminary. The four-digit display uses shared segment lines and separate digit controls. The final display connections and current limiting must be verified before PCB design.

## 2. External Peripherals and Expansion

| Peripheral or interface | Intended configuration | Signal lines | Status |
|---|---|---|---|
| LED expansion | Additional LED channels through Pmod | Depends on module | External expansion confirmed, module selection open |
| Seven-segment display | Additional display modules for projects requiring eight digits | Depends on display and driver | Expansion module selection open |
| HC-SR04 ultrasonic sensor | External Pmod adapter | 2: Trigger and Echo | External connection confirmed, adapter design open |
| Teaching Pmod connectors | At least 2 independent interfaces | 8 per standard 12-pin connector | Minimum confirmed, higher count proposed |
| HDMI-compatible video | Removable 12-bit DVI module through two Pmod connectors | 16 | Preliminary schematic developed |
| Additional GPIO | Breakout of practically accessible unused FPGA I/O | Depends on FPGA and bank allocation | Supervisor direction |
| Logic analyzer connection | Test points or signal header | Depends on selected signals | To be evaluated |

A standard 12-pin Pmod connector provides eight signal contacts, two supply contacts and two ground contacts. Two teaching Pmods provide 16 signal lines. With eight onboard LEDs, a suitable Pmod expansion module can provide eight additional LED channels for the PWM Breathing LED project. This requires compatible LED drivers and sufficient available I/O.

The seven-segment expansion should also support projects requiring eight digits, potentially using multiple modules. The interface must allow students to implement display multiplexing where required by the laboratory exercise. An external display driver must not replace the intended HDL exercise without an appropriate teaching alternative.

The HC-SR04 requires two signal lines from a Pmod interface. For a typical 5 V-powered sensor, the adapter must provide a suitable supply and protect the FPGA input from the Echo voltage. The exact sensor variant and level adaptation circuit remain to be verified.

### Removable Digital Video Module

Two connection options were evaluated.

| Option | Connection | Teaching Pmod availability |
|---|---|---|
| A | Two 8-signal Pmod connectors for the selected 12-bit SDR video interface | At least four Pmod connectors in total to leave two available for teaching |
| B | Dedicated video connector | At least two teaching Pmod connectors independent of video |

The selected 12-bit SDR interface uses 12 data lines, pixel clock, DE, HSYNC and VSYNC. Power, ground and any additional control connections must also be considered. The removable DVI module may use a TFP410 or SiI164 transmitter. The exact installed device still requires confirmation. Direct generation of TMDS signals by the FPGA was also investigated as an alternative.

The Pmod-based connection has been selected for the current design. The exact video transmitter and module configuration still require verification. Video timing, electrical compatibility, connector suitability, DDC, HPD, HDMI 5 V and signal integrity require further verification. A standard Pmod connector is not by itself evidence of high-speed video compatibility.

## 3. Preliminary GPIO Budget

The following configuration was used during the initial comparison of FPGA and SoM candidates. It is retained as a reference and does not represent the current carrier board configuration.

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
| 5. Alarm Clock | Seven-segment display, buttons, buzzer | Onboard display, buttons and buzzer interface |
| 6. Ultrasound HC-SR04 | HC-SR04 via Pmod, seven-segment display | Sensor adapter and onboard display |

This mapping describes the intended coverage of the available project assignments. It does not establish that the proposed hardware can already support every project. Exact module combinations, connector availability and electrical compatibility still need to be verified. The platform is not limited to these six projects.

## 6. Sources

- [DE1 Verilog laboratory repository](https://github.com/tomas-fryza/verilog-examples)
- [DE1 VHDL laboratory repository](https://github.com/tomas-fryza/vhdl-examples)
- Verilog group project assignments for the 2025/26 academic year.
- Supervisor feedback recorded through 22.12.2026.
- [Pmod Interface Specification 1.2.0](https://digilent.com/reference/_media/reference/pmod/pmod-interface-specification-1_2_0.pdf)
- [TI TFP410 datasheet, SLDS145D](https://www.ti.com/lit/ds/symlink/tfp410.pdf)
- [Platform Requirements](requirements/README.md)
- [Architecture Comparison](architecture/architecture_comparison.md)
