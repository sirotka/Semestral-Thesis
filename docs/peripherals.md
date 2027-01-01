# DE1 Hardware Peripheral Requirements

Project: FPGA Development Platform for Digital Systems Education (VUT FEKT)

Last updated: 31.12.2026

Status: Carrier schematic reviewed. Physical hardware verification pending.

The main PCB is intended to provide basic peripherals for BPC-DE1 laboratory exercises. Additional peripherals can be connected through removable modules for more complex exercises and group projects. The current design uses the MuseLab iCESugar-Pro module with a custom carrier PCB. The GPIO allocation and schematic connectivity have been reviewed. Physical operation and the final HDL implementation remain to be verified.

## 1. Onboard Inventory

| Peripheral | Quantity | Usage in DE1 | FPGA I/O | Status |
|---|---|---|---:|---|
| Standard LEDs | 8 | Logic exercises, counters, PWM | 8 | Netlist reviewed |
| Pushbuttons | 5 | Counters, debouncing, group projects | 5 | Netlist reviewed |
| Slide switches | 8 | Logic exercises, comparator, Digital Safe | 8 | Netlist reviewed |
| RGB LED | 1 | Additional colour and PWM exercises | 3 | Schematic reviewed |
| Seven-segment display | 4 digits with central colon | Decoder, counter, multiplexing | 13 | Schematic reviewed |
| Buzzer with physical mute switch | 1 | Alarm Clock | 1 | Schematic reviewed |
| Total | | | 38 | |

The selected four-digit display is the Luckylight KW4-56NCRB. The circuit uses shared segment lines, separate digit controls, and a separate colon control.

The eight switches and five pushbuttons use NMOS input isolation circuits. Their HDL implementation requires internal FPGA pull-ups and corresponding inverted input logic.

The eight monochrome LEDs are independently controlled and are not electrically tied to the switches.

Physical operation of the onboard peripherals has not yet been verified.

## 2. External Peripherals and Expansion

| Peripheral or interface | Intended configuration | Signal lines | Status |
|---|---|---|---|
| LED expansion | Additional LED channels through Pmod | Depends on module | External expansion confirmed, module selection open |
| Seven-segment display | Additional display modules for projects requiring eight digits | Depends on display and driver | Expansion module selection open |
| HC-SR04 ultrasonic sensor | External Pmod adapter | 2: Trigger and Echo | External connection confirmed, adapter design open |
| Teaching Pmod connectors | 5 independent interfaces in the current schematic | 40 total | Schematic reviewed, physical operation pending |
| HDMI-compatible video | Removable 12-bit DVI module through two additional Pmod connectors | 16 | Schematic reviewed, video verification pending |
| Additional GPIO | Breakout of practically accessible unused FPGA I/O | Depends on FPGA and bank allocation | Supervisor direction |
| Logic analyzer connection | Test points or signal header | Depends on selected signals | To be evaluated |

A standard 12-pin Pmod connector provides eight signal contacts, two supply contacts and two ground contacts. The five teaching Pmods in the current schematic provide 40 signal lines without occupying the two connectors reserved for the video module. With eight onboard LEDs, a suitable Pmod expansion module can provide eight additional LED channels for the PWM Breathing LED project. This requires compatible LED drivers and sufficient available I/O.

The seven-segment expansion should also support projects requiring eight digits, potentially using multiple modules. The interface must allow students to implement display multiplexing where required by the laboratory exercise. An external display driver must not replace the intended HDL exercise without an appropriate teaching alternative.

The HC-SR04 requires two signal lines from a Pmod interface. For a typical 5 V-powered sensor, the adapter must provide a suitable supply and protect the FPGA input from the Echo voltage. The exact sensor variant and level adaptation circuit remain to be verified.

### Removable Digital Video Module

Two connection options were evaluated.

| Option | Connection | Teaching Pmod availability |
|---|---|---|
| A | Two 8-signal Pmod connectors for the selected 12-bit SDR video interface | At least four Pmod connectors in total to leave two available for teaching |
| B | Dedicated video connector | At least two teaching Pmod connectors independent of video |

The selected 12-bit SDR interface uses 12 data lines, pixel clock, DE, HSYNC and VSYNC. Power, ground and any additional control connections must also be considered. The removable DVI module may use a TFP410 or SiI164 transmitter. The exact installed device still requires confirmation. Direct generation of TMDS signals by the FPGA was also investigated as an alternative.

The Pmod-based connection has been selected for the current design. Two SN74LVC244APWR buffers are used for the 16 video signals.

DDC and HPD are not implemented in the current video connection. The actual transmitter configuration, HDMI 5 V supply, video timing, connector compatibility, and signal integrity remain subject to further verification.

## 3. Current GPIO Budget

| Interface | FPGA I/O |
|---|---:|
| Standard LEDs | 8 |
| Pushbuttons | 5 |
| Slide switches | 8 |
| Four-digit seven-segment display with colon | 13 |
| RGB LED | 3 |
| Buzzer | 1 |
| Educational Pmods (5 x 8 signals) | 40 |
| Digital video interface | 16 |
| Active GPIO total | 94 |
| Reserved DDC and HPD positions | 3 |
| Unallocated positions | 4 |

The earlier 50-GPIO and 61-GPIO configurations were used during the initial FPGA and SoM comparison and do not represent the current carrier design.

External educational modules share the allocated Pmod signal resources and must not be counted separately.

The GPIO allocation has been reviewed for pin uniqueness and schematic connectivity. Final HDL constraints, timing, peripheral operation, and simultaneous use of expansion interfaces remain subject to further verification.

The current implementation is described in [Educational FPGA Carrier Architecture](architecture/carrier_architecture.md).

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
