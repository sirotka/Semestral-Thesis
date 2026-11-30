# FPGA Development Platform for Digital Systems Education

**Semester project:** FPGA Platform for Teaching Digital Systems  
**University:** Brno University of Technology (BUT), Faculty of Electrical Engineering and Communication (FEEC)  
**Course:** BPC-DE1  
**Supervisor:** doc. Ing. Tomáš Frýza, Ph.D.  
**Status:** Preliminary hardware research completed; architecture selection and detailed feasibility verification pending.

The goal is to design a custom printed circuit board for teaching digital logic in BPC-DE1 laboratory exercises and group projects. Basic I/O components are located on the board, additional peripherals are connected via Pmod, and HDMI-compatible video output is provided by a removable module.

## Development Process

We began work on the platform by researching existing FPGAs and FPGA modules (SoMs). For comparison, we examined their hardware resources, the number of available GPIO pins, form factors, support for development tools, cost, and the availability of components.

The next step was to analyze two implementation options: developing our own printed circuit board with a separate FPGA chip or using a ready-made FPGA module on a specially designed carrier PCB. For both options, we are investigating the specifics of power supply, programming, peripheral connectivity, and pin accessibility.

At the same time, the placement and distribution of the educational peripherals are being worked out. The main board is intended to house only the most essential components, while additional LEDs, seven-segment displays, and sensors will be connected via removable modules. Special attention is being paid to the Pmod interfaces: at least two connectors must remain available for educational tasks even when the video module is connected.

At this stage, we are continuing to compare hardware solutions. Following the selection of an FPGA or module in consultation with the project supervisor, we can proceed to the detailed pin assignment, schematic development, and PCB design in KiCad.

## Architecture Options

- **Option A:** Discrete FPGA mounted directly on a custom educational PCB.
- **Option B:** FPGA system-on-module (SoM) mounted on a custom educational carrier PCB, subject to supervisor approval.

Existing complete development boards are used as reference designs, not as the final implementation. Two connection options are under consideration for the removable video module: Pmod connectors and a dedicated video connector. The final configuration will be discussed with the supervisor. The final video implementation, electrical compatibility and timing still require verification.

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

## Current Project Status

The initial market survey and candidate screening have been completed. The proposed candidate group includes Gowin GW1N-9, Lattice ECP5-25 and Numato Narvi S7. No final FPGA, SoM or video transmitter has been selected. Pin allocation, bank voltages, video timing, component availability and the full implementation cost remain subject to verification. The repository does not yet contain a completed schematic, PCB layout or hardware verification results.
