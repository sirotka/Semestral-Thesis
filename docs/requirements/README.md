# Platform Requirements

Project: FPGA Development Platform for Digital Systems Education

Course: BPC-DE1, VUT FEKT

Last updated: 31.12.2026

## 1. Educational Scope

The platform is intended for laboratory exercises and group projects in the Digital Electronics 1 (BPC-DE1) course. It should provide the hardware resources needed for existing Verilog exercises and allow the use of additional peripherals in future projects. The Digilent Nexys A7-100T, used in previous DE1 teaching, serves as a reference platform.

The semester project focuses on the design of a new educational PCB. Manufacturing and physical testing are not mandatory deliverables at this stage.

## 2. Functional Requirements

| ID | Requirement | Status |
|---|---|---|
| REQ-01 | Support DE1 laboratory exercises and group projects. | Confirmed |
| REQ-02 | Design a new educational PCB. Existing complete development boards are reference designs only. | Confirmed scope |
| REQ-03 | Include eight independently controlled LEDs, eight switches, five pushbuttons, and a four-digit seven-segment display with a central colon. | Confirmed |
| REQ-04 | Provide at least two independent teaching Pmod interfaces while the video module is connected. | Confirmed |
| REQ-05 | Connect additional LEDs, the HC-SR04 sensor and other nonessential peripherals through removable modules. | Confirmed direction |
| REQ-06 | Provide detachable HDMI-compatible video output. VGA is not required. | Implementation selected, hardware verification pending |
| REQ-07 | Make as many accessible FPGA user I/O pins as practical available through suitable connectors. | Supervisor direction |
| REQ-08 | Include an onboard RGB LED and a buzzer with a physical disconnect switch. | Confirmed for current design |
| REQ-09 | Use an open-source HDL development toolchain. | Confirmed |
| REQ-10 | Provide appropriate power distribution, GPIO protection, and safe electrical interfaces. | Verification incomplete, prototype limitation pending supervisor review |

## 3. Peripheral Requirements

The main board should contain only the basic peripherals needed for the initial laboratory exercises. Additional peripherals should be connected when required by a particular exercise or project.

| Peripheral | Intended implementation | Status |
|---|---|---|
| Standard LEDs | Eight onboard, additional LEDs through Pmod | Confirmed |
| Pushbuttons | Five onboard, arranged in a directional cross | Confirmed for current design |
| Switches | Eight onboard | Confirmed |
| RGB LED | One onboard RGB LED | Confirmed for current design |
| Seven-segment display | Four-digit onboard display with a central colon | Confirmed |
| Buzzer | One onboard buzzer with a physical disconnect switch | Confirmed for current design |
| Ultrasonic sensor | External HC-SR04 Pmod adapter with suitable power and signal level adaptation | Confirmed direction |
| Digital video | Removable 12-bit DVI module through two Pmod connectors | Implementation selected, physical verification pending |

The expansion system should support exercises requiring 16 individually controlled LEDs and projects using up to eight seven-segment digits. These resources do not all need to be permanently installed on the main board. The exact peripheral configuration and module connections remain open.

The laboratory and group project inventory is available in [Peripheral Requirements](../peripherals.md).

## 4. Expansion and Electrical Requirements

- At least two independent teaching Pmod interfaces must remain available when the video module is connected.
- The current schematic includes five teaching Pmod connectors and two dedicated video Pmod connectors.
- Educational Pmod interfaces use 3.3 V logic levels.
- External devices operating at different voltages require appropriate signal adaptation.
- Direct connection of 5 V signals to FPGA GPIO is not supported.
- The power supply must support the FPGA, onboard peripherals, and intended external modules.
- The video interface requires verification of timing, signal levels, connector suitability, and signal integrity.

The FPGA Educational Carrier schematic is intended for a restricted educational prototype supplied from a common USB power source. External independently powered peripherals and hot-plug connections are not supported.

The current GPIO protection architecture has been reviewed at the schematic and netlist levels. Complete protection under an internal module power supply fault has not been demonstrated.

Acceptance of the remaining power-off protection limitation by the supervisor is pending. This limitation does not replace the original electrical safety requirement.

## 5. Hardware Architecture

Two implementation options were evaluated:

1. A discrete FPGA mounted directly on a custom educational PCB.
2. An FPGA system-on-module (SoM) mounted on a custom educational carrier PCB. This option was selected using the MuseLab iCESugar-Pro module.

Both options must provide the necessary educational peripherals, expansion interfaces, power supply, clock and programming facilities. The module-based option should use a mechanically suitable connector for repeated use in teaching laboratories.

The MuseLab iCESugar-Pro module with a Lattice ECP5 FPGA has been selected for the custom carrier PCB. The alternatives are described in [Architecture Comparison](../architecture/architecture_comparison.md).

The current implementation is described in [Educational FPGA Carrier Architecture](../architecture/carrier_architecture.md).

## 6. FPGA Selection and Development Tools

The FPGA or module should be evaluated according to the following criteria:

- Logic resources, registers, embedded memory, DSP blocks and clocking resources.
- Available user I/O, voltage banks and compatibility with the required interfaces.
- Configuration, programming and clock requirements.
- Support for Verilog development and the intended SystemVerilog subset.
- Availability of manufacturer documentation and pinout information.
- Mechanical suitability, manufacturing complexity and total implementation cost.
- Component availability and delivery to the Czech Republic.

The selected platform uses an open-source FPGA development flow based on Yosys, nextpnr-ecp5, and Project Trellis. Compatibility with existing DE1 exercises still requires verification. Representative educational examples should be used to verify the selected development flow.

Device and module research is documented in [FPGA Comparison](../references/FPGA_comparison.md) and [FPGA Module Comparison](../references/FPGA_modules_comparison.md).

## 7. Remaining Verification and Design Tasks

- Final component placement, board outline, PCB routing, and design rule checks.
- Physical compatibility of the SO-DIMM socket, FPGA module, and Pmod connectors.
- Completion of component identification and footprint verification.
- Verification of the total USB power budget and regulator performance.
- Supervisor review of the restricted prototype power-off protection limitation.
- Verification of the removable video module configuration and interface timing.
- Completion of HDL constraints and representative educational examples.
- Physical testing of onboard peripherals and expansion interfaces.

## 8. Sources

- [DE1 Verilog laboratory repository](https://github.com/tomas-fryza/verilog-examples)
- [DE1 VHDL laboratory repository](https://github.com/tomas-fryza/vhdl-examples)
- Verilog group project assignments for the 2025/26 academic year.
- Supervisor consultations and project requirements recorded through 22.12.2026.
- Project technical feasibility checkpoint, 23.11.2026.

- Carrier schematic and engineering verification checkpoint, 30.12.2026.
- Project status checkpoint, 31.12.2026.
