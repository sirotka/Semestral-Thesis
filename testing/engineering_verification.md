# Engineering Verification

Project: FPGA Educational Carrier

Project status date: 31.12.2026

## 1. Verification Methodology

The carrier design was evaluated using manufacturer datasheets, existing reference designs, schematic inspection, pin mapping, electrical rule checks, and exported KiCad netlist analysis.

The verification process distinguishes between documented component specifications, reviewed schematic connectivity, and experimental hardware verification.

## 2. Engineering Review Results

| ID | Verification area | Reviewed result | Remaining verification |
|---|---|---|---|
| 01 | GPIO and power-off protection | Restricted prototype architecture reviewed | Internal module F1 fault limitation pending supervisor review |
| 02 | 5 V and 3.3 V power supply | Power topology and component connections reviewed | USB current budget, startup, thermal performance, effective output capacitance |
| 03 | Digital video interface | 16 buffered DVI12 outputs reviewed | Transmitter configuration, HDMI 5 V supply, timing, monitor compatibility |
| 04 | Seven-segment display | KW4-56NCRB pin mapping and 13 control signals reviewed | Current consumption, brightness, physical assembly |
| 05 | RGB LED and buzzer | LED driver connections and hardware mute circuit reviewed | Optical and acoustic performance, physical assembly |
| 06 | LEDs, switches and pushbuttons | Eight independent LED channels and 13 NMOS input circuits reviewed | FPGA pull-up configuration, HDL polarity, debouncing |
| 07 | SO-DIMM interface | TE Connectivity 1473149-4 connector mapping reviewed | Actual module revision, mating geometry and orientation |
| 08 | Pmod connectors | Five teaching and two video connector footprints reviewed | Physical orientation, video connector spacing and mating compatibility |
| 09 | Component and footprint assignment | Footprints assigned to 217 components, current BOM reviewed | 2 incomplete MPN assignments, mechanical and manufacturing verification |
| 10 | FPGA GPIO allocation | 94 active GPIO assignments reviewed for pin uniqueness | Final constraints, HDL implementation and interface timing |
| 11 | PCB implementation | Transfer of all 217 components verified | Board outline, final placement, routing and DRC |

## 3. Electrical Rule Check

| Parameter | Recorded value |
|---|---|
| Schematic | FPGA_Educational_Carrier.kicad_sch |
| KiCad version | 10.0.7 |
| Verification date | 30.12.2026 |
| ERC errors | 0 |
| ERC warnings | 8 |
| Netlist components | 217 |
| Netlist nets | 336 |

The remaining ERC warnings comprise seven isolated reserved labels and one local/global label warning related to SOM_5V_RAW.

The reported ERC was generated before subsequent schematic formatting changes.

A zero-error ERC result does not independently establish electrical compatibility, signal integrity, manufacturing readiness, or functional operation.

## 4. Power Supply Verification

The reviewed design uses the TPS25940ARVCR eFuse and TPS62142RGTR 3.3 V regulator.

The eFuse current limit resistor has a nominal value of 88.7 kohm. The corresponding documented current limit is approximately 0.99 A typical, with a range of 0.90 A to 1.07 A under the specified datasheet conditions.

| Supply | Preliminary load target |
|---|---:|
| Carrier 3.3 V supply | 0.50 A |
| Direct carrier 5 V loads | 0.05 A |

These values are planning assumptions, not measured current consumption or verified supply ratings.

## 5. Digital Video Verification

The current design uses a removable 12-bit DVI Pmod module with 16 FPGA control and data signals.

| Parameter | Value |
|---|---|
| Active resolution | 640 x 480 pixels |
| Total horizontal pixels | 800 |
| Total vertical lines | 525 |
| Target pixel clock | 25.2 MHz |
| Calculated refresh rate | 60 Hz |

The calculated timing configuration does not constitute a verified FPGA-to-transmitter timing result.

Physical video output, transmitter configuration, and monitor compatibility remain untested.

## 6. PCB Implementation Status

The schematic has been transferred to the PCB design environment and preliminary component placement has been initiated.

The saved PCB file was reviewed on 01.01.2027. All 217 component references match the exported KiCad bill of materials. Routing and board outline remain incomplete.

The board outline, final placement, routing, and design rule checks remain incomplete. The carrier is not ready for manufacturing.

## 7. Physical Validation Status

| Test | Status |
|---|---|
| Power-up and startup behaviour | Not performed |
| Supply current measurements | Not performed |
| FPGA programming on the custom carrier | Not performed |
| Onboard peripheral operation | Not performed |
| Pmod interface operation | Not performed |
| Video output to a monitor | Not performed |
| Thermal performance | Not performed |
| Final PCB DRC | Pending |
| Manufacturing and assembly | Not performed |

## 8. Related Documentation

- [Carrier architecture](../docs/architecture/carrier_architecture.md)
- [GPIO and power-off protection](gpio_protection.md)
- [Platform requirements](../docs/requirements/README.md)
- [Peripheral inventory](../docs/peripherals.md)
- [Bill of materials](../bom/FPGA_Carrier_BOM.csv)
