# Educational FPGA Carrier Architecture

Last updated: 31.12.2026

## 1. Selected Architecture

The educational platform consists of a MuseLab iCESugar-Pro FPGA module mounted on a custom carrier PCB designed for BPC-DE1 laboratory exercises and group projects.

The module-based architecture was selected after comparing discrete FPGA devices and FPGA modules. The selected approach reduces the complexity of FPGA assembly, configuration circuitry, and programming interface design, while allowing the carrier board to be adapted to educational requirements.

## 2. FPGA Module

| Parameter | Specification |
|---|---|
| Module | MuseLab iCESugar-Pro |
| FPGA | Lattice LFE5U-25F-6BG256C |
| FPGA family | ECP5 |
| Module interface | 200-pin SO-DIMM |
| Reference clock | 25 MHz |
| External memory | 32 MB SDRAM |
| Configuration memory | 32 MB SPI Flash |
| Programming interface | iCELink |
| HDL development flow | Yosys, nextpnr-ecp5, Project Trellis |

The module provides the FPGA, configuration memory, clock source, programming interface, and internal power supply circuits.

The carrier uses a TE Connectivity 1473149-4 SO-DIMM socket. The connector mapping has been reviewed against the available documentation. Mechanical compatibility and the revision of the physical module remain to be confirmed.

## 3. Carrier Power Architecture

The carrier power supply is derived from the module USB power source.

| Circuit | Component | Function |
|---|---|---|
| 5 V power protection | TPS25940ARVCR | Carrier supply protection |
| 3.3 V regulator | TPS62142RGTR | Regulated peripheral supply |
| Output inductor | XFL4020-222MEC | Buck converter output filter |
| Output capacitor | GRM21BR61A226ME51L | Nominal 22 uF output capacitance |

The carrier 3.3 V supply is separate from the internal FPGA module power rails.

The power topology has been reviewed using manufacturer documentation and the exported schematic netlist. Total USB current availability, startup behaviour, thermal performance, and effective output capacitance remain subject to further verification.

## 4. Onboard Peripherals

| Peripheral | Quantity | FPGA GPIO |
|---|---:|---:|
| Independent monochrome LEDs | 8 | 8 |
| Slide switches | 8 | 8 |
| Pushbuttons | 5 | 5 |
| Four-digit seven-segment display with colon | 1 | 13 |
| RGB LED | 1 | 3 |
| Buzzer with physical mute switch | 1 | 1 |
| Total | | 38 |

The switches and LEDs are independently connected to the FPGA to support flexible implementation of educational logic circuits.

The five pushbuttons are intended to be arranged in a directional cross with a central confirmation button.

The four-digit display is controlled through multiplexing. The RGB LED and buzzer support PWM-based educational exercises.

## 5. Educational Expansion

The current schematic contains five independent educational Pmod interfaces. Each interface provides eight GPIO signals and 3.3 V power connections.

Two additional Pmod connectors are reserved for the removable digital video module. This arrangement allows the video module to be connected without occupying the five teaching interfaces.

The five-port educational expansion configuration is part of the current schematic. Simultaneous operation, peripheral current consumption, and physical connector compatibility have not yet been experimentally validated.

External 5 V devices, including the HC-SR04 ultrasonic sensor, require an appropriate power and signal adaptation circuit.

## 6. Digital Video Interface

The selected video architecture uses a removable 12-bit DVI Pmod module.

| Signal group | FPGA GPIO |
|---|---:|
| Red channel | 4 |
| Green channel | 4 |
| Blue channel | 4 |
| Pixel clock | 1 |
| Horizontal synchronization | 1 |
| Vertical synchronization | 1 |
| Data enable | 1 |
| Total | 16 |

The carrier includes two SN74LVC244APWR buffers for the 16 video signals.

The removable module converts the parallel RGB444 interface into a DVI-compatible digital video signal using an HDMI connector.

The initial video target is 640 x 480 pixels at 60 Hz with a calculated pixel clock of 25.2 MHz.

HDMI audio and CEC are outside the project scope. DDC and HPD signals are not implemented in the current video connection. The actual transmitter configuration, HDMI 5 V supply, interface timing, and monitor compatibility require further verification.

## 7. FPGA GPIO Allocation

| Function | GPIO |
|---|---:|
| Onboard peripherals | 38 |
| Digital video interface | 16 |
| Five educational Pmod interfaces | 40 |
| Active GPIO total | 94 |
| Reserved DDC and HPD positions | 3 |
| Unallocated positions | 4 |
| Candidate GPIO total | 101 |

Five configuration-related contacts are excluded from the 106 published FPGA signal contacts.

The GPIO allocation has been reviewed for pin uniqueness and schematic connectivity. A complete HDL implementation and final constraints verification remain pending.

## 8. GPIO Protection

The current FPGA Educational Carrier schematic includes:

- Series resistors and ESD protection on 40 educational Pmod signal lines.
- Buffered digital video outputs.
- NMOS isolation circuits for eight switches and five pushbuttons.
- Protected carrier power distribution.

The onboard input circuits require FPGA internal pull-up configuration and corresponding inverted input logic.

The schematic is intended for a restricted educational prototype using a common USB power source. Hot-plug connections, independently powered Pmod peripherals, and direct 5 V GPIO connections are not supported.

Complete power-off protection under an internal module fuse fault has not been demonstrated. Acceptance of this limitation by the supervisor remains pending.

## 9. Development Status

The carrier schematic has been reviewed at the component documentation and netlist levels.

The FPGA Educational Carrier schematic baseline passed ERC with zero errors and eight warnings on 30.12.2026. These results precede subsequent schematic formatting changes.

PCB component transfer and preliminary placement have been initiated. Final placement, board outline, routing, DRC, manufacturing, and physical testing remain incomplete.

## 10. References

- [iCESugar-Pro hardware documentation](https://github.com/wuxx/icesugar-pro)
- [iCESugar-Pro module schematic](https://github.com/wuxx/icesugar-pro/blob/master/schematic/iCESugar-Pro-v1.3.pdf)
- [Lattice ECP5 documentation](https://www.latticesemi.com/Products/FPGAandCPLD/ECP5)
- [TPS25940 datasheet](https://www.ti.com/lit/ds/symlink/tps25940.pdf)
- [TPS62142 datasheet](https://www.ti.com/lit/ds/symlink/tps62142.pdf)
- [SN74LVC244A datasheet](https://www.ti.com/lit/ds/symlink/sn74lvc244a.pdf)
- [DVI Pmod reference design](https://codeberg.org/icebreaker-fpga/icebreaker-pmod)
- [Architecture comparison](architecture_comparison.md)
- [Peripheral requirements](../peripherals.md)
- [Reference designs](../references/reference_designs.md)
