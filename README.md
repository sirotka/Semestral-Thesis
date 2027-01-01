# FPGA Development Platform for Digital Systems Education

Semester project: FPGA Platform for Teaching Digital Systems  
University: Brno University of Technology (BUT), Faculty of Electrical Engineering and Communication (FEEC)  
Course: BPC-DE1  
Supervisor: doc. Ing. Tomáš Frýza, Ph.D.  
Status: Carrier schematic reviewed, PCB layout in progress.  
Project status date: 31.12.2026

The goal is to design a custom printed circuit board for teaching digital logic in BPC-DE1 laboratory exercises and group projects. Basic I/O components are located on the carrier board, additional peripherals can be connected via Pmod, and HDMI-compatible video output is planned through a removable module.

## Development Process

We began work on the platform by researching existing FPGAs and FPGA modules (SoMs). For comparison, we examined their hardware resources, the number of available GPIO pins, form factors, support for development tools, cost, and the availability of components.

The next step was to analyze two implementation options: developing our own printed circuit board with a separate FPGA chip or using a ready-made FPGA module on a specially designed carrier PCB. For both options, we are investigating the specifics of power supply, programming, peripheral connectivity, and pin accessibility. After consulting the project supervisor, we selected the MuseLab iCESugar-Pro FPGA module and a custom carrier PCB for further development.

The carrier board includes eight independently controlled LEDs, eight switches, five pushbuttons arranged in a cross, a four-digit seven-segment display with a central colon, an RGB LED, and a buzzer with a physical disconnect switch.

Additional educational peripherals can be connected through Pmod interfaces. The current schematic includes five teaching Pmod connectors and two dedicated Pmod connectors for the removable digital video module. This configuration preserves five teaching interfaces while the video module is connected.

The carrier schematic has been developed in KiCad and reviewed using manufacturer documentation, reference designs, electrical rule checks, and exported netlist analysis. PCB layout has been initiated, but component placement, routing, and final design rule checks remain incomplete.

## Architecture Options

- **Option A:** Discrete FPGA mounted directly on a custom educational PCB.
- **Option B:** FPGA system-on-module (SoM) mounted on a custom educational carrier PCB. This option was selected using the MuseLab iCESugar-Pro module.

Existing complete development boards are used as reference designs, not as the final implementation. Two connection options were considered for the removable video module: Pmod connectors and a dedicated video connector. The Pmod-based video connection has been selected for the current design. The final video implementation, electrical compatibility and timing still require verification.

## Selected Hardware Platform

| Parameter | Current design |
|---|---|
| FPGA module | MuseLab iCESugar-Pro |
| FPGA family | Lattice ECP5-25F |
| Module connector | 200-pin SO-DIMM |
| Development tools | Yosys, nextpnr-ecp5, Project Trellis |
| Onboard peripherals | 8 LEDs, 8 switches, 5 pushbuttons, 4-digit display with colon, RGB LED, buzzer |
| Educational expansion | 5 teaching Pmod connectors |
| Digital video | Removable 12-bit DVI Pmod module |
| Active FPGA GPIO | 94 |
| Carrier power supply | Protected 5 V and regulated 3.3 V |
| Design software | KiCad 10 |
| Hardware implementation | Custom educational carrier PCB |

The selected architecture uses the FPGA, configuration memory, clock source, and programming interface provided by the iCESugar-Pro module. The custom carrier PCB provides power distribution, educational peripherals, expansion interfaces, and GPIO protection.

## Project Documentation

| Document | Description |
|---|---|
| [Educational requirements](docs/requirements/README.md) | Functional and educational platform requirements |
| [Peripheral requirements](docs/peripherals.md) | Laboratory and group-project peripheral inventory |
| [FPGA comparison](docs/references/FPGA_comparison.md) | Comparison of individual FPGA devices |
| [FPGA module comparison](docs/references/FPGA_modules_comparison.md) | Comparison of FPGA SoMs and core modules |
| [Architecture comparison](docs/architecture/architecture_comparison.md) | Comparison of discrete FPGA and SoM-based implementations |
| [Selected carrier architecture](docs/architecture/carrier_architecture.md) | Current hardware architecture, GPIO allocation and interfaces |
| [Technical feasibility](docs/architecture/technical_feasibility.md) | Technical evaluation and implementation feasibility |
| [Reference designs](docs/references/reference_designs.md) | Existing educational platforms and hardware references |
| [Discrete FPGA block diagram](hardware/diagrams/Discrete_FPGA_Architecture.png) | Initial discrete FPGA architecture concept |
| [FPGA SoM block diagram](hardware/diagrams/FPGA_SoM_Architecture.png) | Initial SoM-based architecture concept |
| [KiCad project](hardware/kicad/) | Carrier schematic and PCB design files |
| [Schematic documentation](hardware/kicad/FPGA_Educational_Carrier.pdf) | Complete 14-sheet carrier schematic |
| [Datasheets](docs/datasheets/) | Collected manufacturer documentation |
| [KiCad BOM](bom/FPGA_Carrier_BOM.csv) | Current component list exported from KiCad |
| [Engineering verification](testing/engineering_verification.md) | Engineering review results and remaining validation |
| [GPIO protection](testing/gpio_protection.md) | GPIO protection architecture and prototype operating restrictions |

## Current Project Status

The current schematic baseline, FPGA Educational Carrier, was reviewed on 30.12.2026 using KiCad 10.0.7. The electrical rule check reported zero errors and eight warnings. The exported netlist contained 217 components and 336 nets.

| Development stage | Status |
|---|---|
| FPGA and module comparison | Completed |
| Hardware architecture selection | Completed |
| Carrier schematic design | Developed and reviewed |
| Electrical and GPIO verification | Documentary and netlist checks performed |
| Component and footprint verification | Partially completed |
| HDL and timing verification | Partially completed |
| PCB placement | Started |
| PCB routing and final DRC | Pending |
| Manufacturing and assembly | Not performed |
| Physical hardware testing | Not performed |

The FPGA Educational Carrier schematic is intended for a restricted educational prototype operating from a common USB power source. The use of independently powered Pmod devices, hot-plug connections, and direct 5 V GPIO signals is not supported. Complete protection against an internal module power supply fault has not been demonstrated.

Acceptance of the remaining power-off protection limitation by the project supervisor is pending.

The reported ERC results apply to the reviewed FPGA Educational Carrier schematic baseline before subsequent schematic formatting changes. The published KiCad project and schematic PDF reflect the current hardware design snapshot.

The carrier PCB is not ready for manufacturing. Physical compatibility, power consumption, video timing, signal integrity, and functional operation remain subject to further verification.
