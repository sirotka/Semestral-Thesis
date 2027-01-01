# GPIO and Power-Off Protection

Project: FPGA Educational Carrier

Review date: 30.12.2026

## 1. Engineering Problem

The iCESugar-Pro module and the carrier board use separate power supply circuits. Under certain fault conditions, the carrier peripherals may remain powered while the internal FPGA supply rails are no longer active.

External signals applied to an unpowered FPGA may cause unwanted current injection and backfeeding.

The protection architecture addresses this problem within the operating conditions of an educational prototype.

## 2. Selected Protection Architecture

| Circuit | Component | Quantity | Function |
|---|---|---:|---|
| Pmod series resistors | RC0603FR-07200RL, 200 ohm | 40 | Series current limitation |
| ESD protection arrays | TPD4E1U06DBVR | 10 | Transient protection |
| Video output buffers | SN74LVC244APWR | 2 | Buffering of 16 video signals |
| Onboard input isolation | 2N7002BK,215 | 13 | Isolation of switch and pushbutton inputs |
| Onboard input resistors | RC0603FR-071KL, 1 kohm | 13 | Input circuit resistance |

The educational Pmod interfaces use series resistors and ESD protection on all 40 signal channels.

The digital video interface uses two eight-channel buffers. The eight switches and five pushbuttons use individual NMOS isolation circuits.

A more complex architecture based on active bidirectional isolation and internal module rail monitoring was investigated but was not selected for the restricted educational prototype.

## 3. Schematic Verification

| Verification | Result |
|---|---|
| Educational Pmod channels | 40 reviewed |
| Buffered video outputs | 16 reviewed |
| Isolated onboard inputs | 13 reviewed |
| ERC errors | 0 |
| ERC warnings | 8 |

These results apply to the schematic baseline reviewed on 30.12.2026.

The verification establishes schematic connectivity within the scope of the performed checks. It does not establish physical electrical safety or successful hardware operation.

## 4. Prototype Operating Conditions

- Use a single common USB power source.
- Use only 3.3 V-compatible teaching Pmod devices.
- Power down the system before connecting or disconnecting peripherals.
- Do not use independently powered or self-powered Pmod devices.
- Do not connect 5 V signals directly to FPGA GPIO.
- Use an appropriate protected adapter for the HC-SR04 sensor.

The onboard switch and pushbutton inputs require FPGA internal pull-ups and inverted input logic in the HDL implementation.

## 5. Remaining Electrical Limitations

The series resistors and ESD protection do not provide complete isolation of unpowered FPGA GPIO.

An internal iCESugar-Pro fuse F1 fault may interrupt the module power supply while the carrier remains powered. Complete protection against backfeeding under this condition has not been demonstrated.

Representative I2C, SPI, PWM, and UART interfaces require physical verification. The effect of the 200 ohm series resistors on signal levels and rise times must also be evaluated.

The restricted prototype architecture was accepted by the student on 30.12.2026. Acceptance of the remaining power-off protection limitation by the supervisor is pending.

## 6. References

- [iCESugar-Pro schematic](https://github.com/wuxx/icesugar-pro/blob/master/schematic/iCESugar-Pro-v1.3.pdf)
- [Lattice ECP5 datasheet](https://www.latticesemi.com/api/document/download?id=50461)
- [Digilent Nexys A7 reference schematic](https://digilent.com/reference/_media/reference/programmable-logic/nexys-a7/nexys-a7-d2-sch.pdf)
- [TPD4E1U06 datasheet](https://www.ti.com/lit/ds/symlink/tpd4e1u06.pdf)
- [SN74LVC244A datasheet](https://www.ti.com/lit/ds/symlink/sn74lvc244a.pdf)
- [Carrier architecture](../docs/architecture/carrier_architecture.md)
