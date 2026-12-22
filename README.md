# FPGA Development Platform for Digital Systems Education

**Semester project:** FPGA Platform for Teaching Digital Systems  
**University:** Brno University of Technology (BUT), Faculty of Electrical Engineering and Communication (FEEC)  
**Course:** BPC-DE1  
**Supervisor:** doc. Ing. Tomáš Frýza, Ph.D.  
**Status:** FPGA module selected. Preliminary carrier PCB schematics developed in KiCad.

The goal is to design a custom printed circuit board for teaching digital logic in BPC-DE1 laboratory exercises and group projects. Basic I/O components are located on the carrier board, additional peripherals can be connected via Pmod, and HDMI-compatible video output is planned through a removable module.

## Development Process

We began work on the platform by researching existing FPGAs and FPGA modules (SoMs). For comparison, we examined their hardware resources, the number of available GPIO pins, form factors, support for development tools, cost, and the availability of components.

The next step was to analyze two implementation options: developing our own printed circuit board with a separate FPGA chip or using a ready-made FPGA module on a specially designed carrier PCB. For both options, we are investigating the specifics of power supply, programming, peripheral connectivity, and pin accessibility. After consulting the project supervisor, we selected the MuseLab iCESugar-Pro FPGA module and a custom carrier PCB for further development.

At the same time, the placement and distribution of the educational peripherals are being worked out. The main board is intended to house the essential components, including LEDs, switches, pushbuttons, and a four-digit display, while additional peripherals can be connected via removable modules. Special attention is being paid to the Pmod interfaces: at least two connectors must remain available for educational tasks even when the video module is connected.

At this stage, preliminary carrier PCB schematics have been developed in KiCad, including power supplies, basic I/O peripherals, and Pmod/video interfaces. Component selection and electrical verification are ongoing, while PCB layout is the next development step.

## Architecture Options

- **Option A:** Discrete FPGA mounted directly on a custom educational PCB.
- **Option B:** FPGA system-on-module (SoM) mounted on a custom educational carrier PCB. This option was selected using the MuseLab iCESugar-Pro module.

Existing complete development boards are used as reference designs, not as the final implementation. Two connection options were considered for the removable video module: Pmod connectors and a dedicated video connector. The Pmod-based video connection has been selected for the current design. The final video implementation, electrical compatibility and timing still require verification.

## Project Documentation

| Document | Description |
|---|---|
| [Educational requirements](docs/requirements/README.md) | Requirements documentation (in progress) |
| [Peripheral requirements](docs/Peripherals.md) | Laboratory and group-project peripheral inventory (preliminary) |
| [FPGA comparison](docs/references/FPGA_comparison.md) | Comparison of individual FPGA devices |
| [FPGA module comparison](docs/references/FPGA_modules_comparison.md) | Comparison of FPGA SoMs and core modules |
| [Architecture comparison](docs/architecture/architecture_comparison.md) | Comparison of discrete FPGA and SoM-based implementations |
| [Discrete FPGA block diagram](hardware/diagrams/Discrete_FPGA_Architecture.png) | Preliminary custom PCB architecture |
| [FPGA SoM block diagram](hardware/diagrams/FPGA_SoM_Architecture.png) | Preliminary custom carrier architecture |
| [Datasheets](docs/datasheets/) | Collected manufacturer documentation |
| [Bill of Materials](bom/FPGA_Carrier_BOM.xlsx) | Preliminary component list |

## Current Project Status

The initial market survey, candidate screening, and architecture selection have been completed. The selected platform uses the MuseLab iCESugar-Pro FPGA module with a custom carrier PCB. Preliminary KiCad schematics and a component list have been prepared. Final pin assignments, electrical compatibility, video timing, component footprints, and PCB layout still require verification. The board has not yet been manufactured or tested.
