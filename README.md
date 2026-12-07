# Industrial Automation Controller — STM32 & Modbus RTU

## Overview

An STM32-based embedded controller designed for industrial-style automation, data acquisition, and control applications.

The hardware integrates galvanically isolated analog and digital interfaces, RS485 communication, relay outputs, isolated power conversion, and embedded monitoring peripherals.

The electronic schematic and four-layer PCB are designed using Altium Designer.

## Key Features

- STM32G431CBU6 microcontroller
- ARM Cortex-M4 architecture
- Four-layer PCB
- Galvanic isolation between logic and field domains
- RS485 communication with Modbus RTU
- Four analog input channels
- Two analog output channels
- Four digital input channels
- Two digital output channels
- Two SPDT relay outputs
- 0–5 V and 4–20 mA analog interfaces
- Isolated DC-DC power supply
- USB-C programming and debugging
- OLED display and local control buttons
- EEPROM configuration storage
- MicroSD data logging
- RTC battery backup
- Input voltage and current monitoring

## Technical Specifications

| Parameter | Specification |
|---|---|
| Microcontroller | STM32G431CBU6 |
| CPU architecture | ARM Cortex-M4 |
| CPU frequency | Up to 170 MHz |
| Input voltage | 7–28 V DC |
| Logic supply | 3.3 V |
| Isolated supply | 5 V |
| Communication | RS485 |
| Communication protocol | Modbus RTU |
| ADC resolution | 12 bits |
| DAC resolution | 12 bits |
| External EEPROM | 4 KB |
| Display | 0.96-inch OLED |
| Storage | MicroSD |
| Programming interface | USB DFU / SWD |
| PCB layers | 4 |
| PCB design software | Altium Designer |
| Firmware development | STM32CubeIDE |

The listed electrical characteristics are based on the original design documentation and require independent verification.

## Input and Output Interfaces

| Interface | Channels | Design Specification |
|---|---:|---|
| Analog inputs | 4 | 0–5 V / 4–20 mA |
| Analog outputs | 2 | 0–5 V / 4–20 mA |
| Digital inputs | 4 | 24 V DC signaling |
| Digital outputs | 2 | 24 V DC, sinking outputs |
| Relay outputs | 2 | SPDT, 30 V DC / 50 V AC (ELV only) |
| RS485 | 1 | Isolated Modbus RTU |
| I2C expansion | 1 | Isolated 3.3 V / 5 V |

## Hardware Architecture

![Hardware Architecture](Documentation/datasheet/general_block_diagram.png)

### Power Supply

The power supply architecture includes:

- Input reverse-polarity protection
- Resettable overcurrent protection
- TVS transient protection
- Buck conversion to 5 V
- Linear regulation to 3.3 V
- Isolated DC-DC conversion for field-side circuits
- INA226 voltage and current monitoring

![Power Supply Architecture](Documentation/datasheet/power-supply-block-diagram.png)

### Microcontroller

The STM32G431CBU6 manages analog signal acquisition, output control, Modbus communication, peripheral interfaces, and local automation logic.

### Galvanic Isolation

The PCB is divided into two electrical domains:

**Logic domain:**

- Microcontroller
- EEPROM
- RTC
- OLED display
- USB communication
- Local user interface

**Field domain:**

- Analog inputs and outputs
- Digital inputs and outputs
- Relay interfaces
- RS485 communication
- Isolated I2C expansion

The domains use separate ground references and are interconnected through dedicated isolation components.

### RS485 Communication

The RS485 interface uses a MAX485 transceiver and digital isolators. The interface includes termination, biasing, transient protection, and communication status indicators.

### Analog Interfaces

The analog channels support selectable voltage and current-loop operation through isolated signal-conditioning circuits.

### Digital Interfaces

The digital interfaces use optocoupler isolation and low-side switching circuits for external signaling and load control.

### Relay Outputs

Two SPDT mechanical relays provide isolated switching capabilities for extra-low-voltage loads within the documented ratings.

## Main Components

| Component | Function |
|---|---|
| STM32G431CBU6 | Embedded control |
| MAX485 | RS485 communication |
| NSI1200 | Analog isolation |
| CA-IS3722 | Digital isolation |
| ISO1540 | I2C isolation |
| LTV-356T | Optocoupler isolation |
| INA226 | Voltage and current monitoring |
| AT24C32BN | Configuration EEPROM |
| DS3231 | Real-time clock |
| SSD1306 | OLED display controller |

## Modbus RTU

The firmware provides access to physical and virtual I/O through the Modbus register model.

| Register Type | Function |
|---|---|
| Coils | Digital and relay output control |
| Discrete inputs | Digital input states |
| Input registers | Analog input measurements |
| Holding registers | Analog output configuration |
| Virtual registers | Intermediate automation variables |

## PCB Design Considerations

- Four-layer PCB stack-up
- Continuous galvanic isolation barrier
- Separation of logic and field ground domains
- Mixed-signal PCB layout
- Analog signal integrity
- RS485 termination and biasing
- Power supply filtering
- ESD and transient protection
- Relay switching noise management
- Thermal management
- Creepage and clearance verification
- Design for manufacturing and assembly

## Mechanical Design

The repository includes STEP models and mechanical drawings for enclosure integration, mounting, and connector alignment.

## Repository Structure

| Directory | Description |
|---|---|
| `Hardware/` | Altium Designer project, schematics, PCB layout and mechanical files |
| `Firmware/` | STM32CubeIDE firmware source files |
| `Documentation/` | Technical datasheet, schematics and engineering diagrams |
| `LICENCE-CERN-OHL-S-2.0.txt` | Hardware license |
| `LICENCE-MIT.txt` | Software license |

## Technical Documentation

- [Technical Datasheet](Documentation/datasheet/datasheet.pdf)
- [Electronic Schematics](Documentation/schematics.pdf)
- [Mounting Dimensions](Documentation/mounting_holes.pdf)
- [Copper Layers](Hardware/copper_layers.pdf)
- [PCB Layer Stack](Hardware/layer_stack_legend.pdf)

## Design Verification

| Verification | Status |
|---|---|
| Schematic review | Pending independent verification |
| Electrical Rule Check | Pending |
| PCB layout review | Pending |
| Design Rule Check | Pending |
| Isolation validation | Pending |
| Analog input accuracy | Pending |
| Analog output accuracy | Pending |
| Modbus communication | Pending independent verification |
| Thermal analysis | Pending |
| EMC testing | Pending |
| Industrial certification | Not certified |

## Safety and Limitations

This hardware is intended for engineering education and controlled laboratory experimentation.

It has not been certified for industrial, electrical safety, EMC, or functional safety standards. It must not be used in mains-voltage installations, safety-critical systems, or regulated industrial applications without appropriate engineering review, testing, and approval.

## License

Hardware: CERN Open Hardware Licence Version 2 — Strongly Reciprocal (CERN-OHL-S-2.0).

Software: MIT License, except third-party components governed by their respective licenses.

Original design and documentation: [DarcyJProjects](https://github.com/DarcyJProjects/embedded-controller).

Modification notice — December 7, 2026: repository organization and technical documentation updated. No electrical design modifications or independent hardware validation are claimed at this stage.

### Third-Party Acknowledgements

- [Petteri Aimonen — LaTeX Datasheet Template](https://github.com/PetteriAimonen/latex-datasheet-template), LPPL-1.3c.
- [afiskon — STM32 SSD1306 Driver](https://github.com/afiskon/stm32-ssd1306), MIT.
- [kiwih — STM32 SPI SD Card and FatFS Tutorial](https://01001000.xyz/2020-08-09-Tutorial-STM32CubeIDE-SD-card/).

See the original license files and third-party notices for applicable terms.