
## Overview

The GripRx Motor Board firmware was developed for Team 103's GripRx project in EGR 304 Embedded Systems Design.

The firmware was written in C using MPLAB X IDE, the XC8 compiler, and MPLAB Code Configurator (MCC) for the PIC18F57Q43 Curiosity Nano microcontroller.

The Motor Board firmware is responsible for controlling the DC gear motor, monitoring the HOME and END switches, processing force-related signals, and communicating with the Force Sensing Board.

## Development Environment

| Component | Description |
|---|---|
| Microcontroller | PIC18F57Q43 Curiosity Nano |
| Programming Language | C |
| IDE | MPLAB X IDE v6.35 |
| Compiler | XC8 v3.10 |
| Configuration Tool | MPLAB Code Configurator (MCC) |
| Serial Communication | UART |
| Baud Rate | 9600 |
| Debugging Tool | PuTTY |

## Firmware Functionality

The final Motor Board firmware implements the following functions:

- Forward, reverse, and stop motor operations.
- HOME and END limit switch monitoring.
- Time-based motor position estimation.
- Analog force signal acquisition.
- FORCE_OK digital signal monitoring.
- UART communication with the Force Sensing Board.
- Motor operating timeouts.
- Debug LED and push button functionality.
- USB serial debugging and status messages.

## Microcontroller Pin Configuration

| Pin | Signal | Function |
|---|---|---|
| RB3 | Motor IN1 | DRV8871 digital control input |
| RD1 | Motor IN2 | DRV8871 digital control input |
| RD2 | LIMIT_HOME | HOME switch input |
| RD3 | LIMIT_END | END switch input |
| RD5 | DEBUG_LED | Debug LED output |
| RD6 | DEBUG_BUTTON | Debug push button input |
| RB5 | FORCE_OK | Digital force safety input |
| RA0 | FORCE_ANA | Analog force measurement input |
| RC2 | UART1 TX | Communication transmit |
| RC3 | UART1 RX | Communication receive |
| RF0 | USB Serial | Debug communication |
| RF1 | USB Serial | Debug communication |

## Motor Control

The PIC18F57Q43 controls the DRV8871 H-bridge motor driver through two digital outputs, RB3 and RD1.

The firmware supports three motor operations:

- Forward movement.
- Reverse movement.
- Motor stop.

Motor position is estimated using operating time rather than an integrated position encoder. The HOME and END switches provide travel limit inputs.

## Force Monitoring

The Motor Board receives two force-related signals from the Force Sensing Board:

- **FORCE_OK:** Digital signal used to monitor whether motor operation is permitted.
- **FORCE_ANA:** Analog voltage representing the measured force.

The analog input is converted using the microcontroller's ADC and mapped from a 0–5 V input range to an estimated force range of 0–40 kg.

## UART Communication

The Motor Board communicates with the Force Sensing Board using UART1 at 9600 baud with an 8-bit data format, no parity, and one stop bit.

ASCII messages are used to exchange information between the boards.

The firmware receives force setpoint commands and transmits motor status information.

USB serial communication is also used to display debugging information through PuTTY during development and system testing.

## Firmware Testing Modes

The firmware includes three testing modes to simplify development and troubleshooting.

| Mode | Description |
|---|---|
| TEST_MODE 1 | Initial hardware bring-up and debugging |
| TEST_MODE 2 | Individual motor testing |
| TEST_MODE 3 | Integrated system operation |

The final firmware uses TEST_MODE 3 for integrated system operation.

## Resources

The complete MPLAB X project contains the Motor Board firmware, MCC-generated files, peripheral configurations, and project settings.

[Download Final Motor Board MPLAB X Project (ZIP)](GripRx_Motor_Board_Firmware.zip)

## Conclusion

The Motor Board firmware was developed to integrate motor control, force monitoring, limit switch monitoring, and communication within the GripRx system.

The firmware was used during individual board testing and system integration. The development process provided practical experience with embedded C programming, microcontroller peripherals, UART communication, ADC measurements, motor control, and hardware debugging.
