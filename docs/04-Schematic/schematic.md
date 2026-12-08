## Overview

This schematic shows the **GripRx Motor Board**, designed for Team 103's GripRx project in EGR 304 Embedded Systems Design.

**Sheet 1** contains the 9 V power input, reverse-polarity protection diode, and L7805 5 V linear regulator. It also includes the PIC18F57Q43 Curiosity Nano microcontroller, Nano power isolation jumpers, an 8-pin ribbon connector to the Force Sensing Board, a spare GPIO header, and test points for power and control signals.

**Sheet 2** contains the DRV8871 H-bridge motor driver controlling the DFRobot FIT0492-A DC gear motor. It includes motor power filtering capacitors, a current-limit resistor, HOME and END limit switch circuits with pull-up resistors and filtering capacitors, and a debug push button and LED.

In the final implementation, the PIC18F57Q43 controls the motor through two digital outputs, RB3 and RD1, allowing forward, reverse, and stop operations. Motor position is estimated using operating time, while the HOME and END switches provide travel limits.

During system testing, toggle switches were used as substitutes for the originally selected limit switches.

The Motor Board communicates with the Force Sensing Board through UART1 at 9600 baud and monitors the FORCE_OK and FORCE_ANA signals. USB serial communication is also used for debugging and monitoring the system status.

The schematic was created in KiCad and passed the Electrical Rules Checker (ERC) with **0 errors and 0 warnings**.

## Schematic Drawings

![GripRx Motor Board - Sheet 1](GripRx_Motor_Board_Page1.png)

**Figure 1.** Sheet 1: Power supply, microcontroller,
ribbon connector, GPIO header, and test points.

![GripRx Motor Board - Sheet 2](GripRx_Motor_Board_Page2.png)

**Figure 2.** Sheet 2: DRV8871 motor driver, DC gear motor,
HOME and END limit switch circuits, and debug circuitry.

## Resources

- [Final Schematic (PDF)](GripRx_Final_Schematic.pdf)
- [KiCad Project (ZIP)](GripRx_Motor_Board_Project.zip)
