# Platform Requirements

Project: FPGA Development Platform for Digital Systems Education

Course: BPC-DE1, VUT FEKT

Last updated: 30.11.2026

## 1. Educational Scope

The platform is intended for laboratory exercises and group projects in the Digital Electronics 1 (BPC-DE1) course. It should provide the hardware resources needed for existing Verilog exercises and allow the use of additional peripherals in future projects. The Digilent Nexys A7-100T, used in previous DE1 teaching, serves as a reference platform.

The semester project focuses on the design of a new educational PCB. Manufacturing and physical testing are not mandatory deliverables at this stage.

## 2. Functional Requirements

| ID | Requirement | Status |
|---|---|---|
| REQ-01 | Support DE1 laboratory exercises and group projects. | Confirmed |
| REQ-02 | Design a new educational PCB. Existing complete development boards are reference designs only. | Confirmed scope |
| REQ-03 | Include approximately four standard LEDs and pushbuttons on the main board. | Confirmed direction, exact button count open |
| REQ-04 | Provide at least two usable Pmod interfaces. | Confirmed |
| REQ-05 | Connect additional LEDs, the HC-SR04 sensor and other nonessential peripherals through removable modules. | Confirmed direction |
| REQ-06 | Provide detachable HDMI-compatible video output. VGA is not required. | Confirmed, implementation open |
| REQ-07 | Make as many accessible FPGA user I/O pins as practical available through suitable connectors. | Supervisor direction |

## 3. Peripheral Requirements

The main board should contain only the basic peripherals needed for the initial laboratory exercises. Additional peripherals should be connected when required by a particular exercise or project.

| Peripheral | Intended implementation | Status |
|---|---|---|
| Standard LEDs | Approximately four onboard, additional LEDs through Pmod | Confirmed direction |
| Pushbuttons | Onboard | Confirmed direction, quantity open |
| Switches | Compact switches, location and quantity to be determined | Proposed |
| RGB LED | Four-pin RGB LED with a common terminal | Suggested |
| Seven-segment display | External module with approximately four digits, preferably with decimal points and a central colon | Recommended, final arrangement open |
| Buzzer | Optional onboard buzzer with a physical disconnect switch | Suggested |
| Ultrasonic sensor | External HC-SR04 Pmod adapter with suitable power and signal level adaptation | Confirmed direction |
| Digital video | Removable HDMI-compatible video module | Confirmed function, implementation open |

The expansion system should support exercises requiring 16 individually controlled LEDs and projects using up to eight seven-segment digits. These resources do not all need to be permanently installed on the main board. The exact peripheral configuration and module connections remain open.

The laboratory and group project inventory is available in [Peripheral Requirements](../Peripherals.md).

## 4. Expansion and Electrical Requirements

- At least two teaching Pmod interfaces should remain available when the video module is connected.
- More than two Pmod connectors are desirable if the available FPGA I/O permits it.
- Standard 3.3 V Pmod devices must be connected using compatible signal levels. Level translation must be provided where necessary.
- The power supply must support the FPGA, onboard peripherals and intended external modules.
- An additional external power input and connections for a logic analyzer should be considered.
- The video interface requires separate verification of timing, signal levels, connector suitability and signal integrity.

The final number of expansion connectors, pin assignments, supply voltages and supported video modes will be determined during hardware design. Two connection options for the removable video module are under consideration: Pmod connectors and a dedicated video connector. The final configuration will be discussed with the supervisor.

## 5. Hardware Architecture

Two implementation options are being evaluated:

1. A discrete FPGA mounted directly on a custom educational PCB.
2. An FPGA system-on-module (SoM) mounted on a custom educational carrier PCB. This option requires supervisor approval.

Both options must provide the necessary educational peripherals, expansion interfaces, power supply, clock and programming facilities. The module-based option should use a mechanically suitable connector for repeated use in teaching laboratories. SO-DIMM modules are not preferred.

Neither the final architecture nor the FPGA device has been selected. The alternatives are described in [Architecture Comparison](../architecture/architecture_comparison.md).

## 6. FPGA Selection and Development Tools

The FPGA or module should be evaluated according to the following criteria:

- Logic resources, registers, embedded memory, DSP blocks and clocking resources.
- Available user I/O, voltage banks and compatibility with the required interfaces.
- Configuration, programming and clock requirements.
- Support for Verilog development and the intended SystemVerilog subset.
- Availability of manufacturer documentation and pinout information.
- Mechanical suitability, manufacturing complexity and total implementation cost.
- Component availability and delivery to the Czech Republic.

An open-source FPGA development flow is preferred, but the final choice of tools and the compatibility with the existing Vivado-based DE1 workflow still need to be agreed upon. Representative educational examples should be used to verify the selected development flow.

Device and module research is documented in [FPGA Comparison](../references/FPGA_comparison.md) and [FPGA Module Comparison](../references/FPGA_modules_comparison.md).

## 7. Open Design Decisions

- Final FPGA device or module and hardware architecture.
- Exact number and placement of buttons, switches, displays and expansion connectors.
- Physical pin assignment and I/O bank voltage configuration.
- Video transmitter, video connector and supported video modes.
- Power supply, programming interface and measurement connections.
- Development toolchain and estimated manufacturing cost.

## 8. Sources

- [DE1 Verilog laboratory repository](https://github.com/tomas-fryza/verilog-examples)
- [DE1 VHDL laboratory repository](https://github.com/tomas-fryza/vhdl-examples)
- Verilog group project assignments for the 2025/26 academic year.
- Supervisor consultations and project requirements recorded through 22.11.2026.
- Project technical feasibility checkpoint, 23.11.2026.
