
## Overview

The GripRx Motor Board is a two-layer PCB designed in KiCad for Team 103's GripRx project in EGR 304 Embedded Systems Design.

The PCB integrates the PIC18F57Q43 Curiosity Nano microcontroller, DRV8871 H-bridge motor driver, L7805 voltage regulator, power supply circuitry, limit switch circuits, communication connector, and debugging components.

The board was designed, manufactured, assembled, programmed, and used during system integration and testing.

## PCB Layout

The images below show the final front and back PCB layouts, including component placement, copper traces, and mounting holes.

### Front PCB Layout

![GripRx Motor Board - Front](GripRx_PCB_Front.png)

**Figure 1.** Final front PCB layout in KiCad.

### Back PCB Layout

![GripRx Motor Board - Back](GripRx_PCB_Back.png)

**Figure 2.** Final back PCB layout in KiCad.

### PCB Layout PDF

The complete PCB layout is available as a downloadable PDF, including the front and back copper layers, silkscreen, and solder mask.

[Download GripRx PCB Layout PDF](GripRx_PCB_Layout.pdf)

## Manufactured PCB

The GripRx Motor Board was manufactured as a two-layer PCB. The following photographs show the physical board before component assembly.

### Bare PCB - Front

![Bare GripRx Motor Board - Front](Bare_PCB_Front.jpg)

**Figure 3.** Front view of the manufactured Motor Board before component assembly.

### Bare PCB - Back

![Bare GripRx Motor Board - Back](Bare_PCB_Back.jpg)

**Figure 4.** Back view of the manufactured Motor Board before component assembly.

## Assembled PCB

After manufacturing, the electronic components were soldered onto the PCB. The assembled Motor Board includes the PIC18F57Q43 Curiosity Nano, motor driver, voltage regulator, resistors, capacitors, LEDs, connectors, and debugging circuitry.

The DC gear motor and two external switches were connected to the Motor Board for testing. Toggle switches were used as substitutes for the originally selected HOME and END limit switches.

### Assembled PCB - Front

![Assembled GripRx Motor Board - Front](Assembled_PCB_Front.jpg)

**Figure 5.** Front view of the assembled Motor Board with the connected DC gear motor and external switches.

### Assembled PCB - Back

![Assembled GripRx Motor Board - Back](Assembled_PCB_Back.jpg)

**Figure 6.** Back view of the assembled Motor Board showing solder joints and external wiring connections.

## PCB Assembly and Testing

Following assembly, the Motor Board was programmed and tested to evaluate its functionality.

The main functions implemented and tested included:

- 9 V power input and 5 V voltage regulation.
- Forward, reverse, and stop motor operations.
- HOME and END switch monitoring.
- Debug LED and push button functionality.
- UART communication.
- Analog force signal monitoring.
- FORCE_OK signal monitoring.
- Integration with the Force Sensing Board.

During system integration, shared grounding and electrical noise affected the analog force measurements. This identified opportunities for improving grounding, connector design, and signal reliability in future hardware revisions.

## KiCad Project Files

Download the complete GripRx Motor Board KiCad project, including the PCB layout, schematics, and custom libraries.

[Download GripRx KiCad Project (ZIP)](GripRx_KiCad_Project_Final.zip)

## PCB Manufacturing Files

The Gerber and drill files used for manufacturing the GripRx Motor Board are available below.

[Download GripRx Motor Board Gerber Files (ZIP)](GripRx_Motor_Board_2_Gerbers.zip)

## Design Rules Check (DRC)

The GripRx Motor Board was verified using KiCad's Design Rules Checker before manufacturing.

- 0 DRC violations
- 0 unconnected pads
- 0 footprint errors

[Download DRC Confirmation Report (PDF)](GripRx_DRC_Confirmation.pdf)

## Design for Manufacturing (DFM) Analysis

The GripRx Motor Board Gerber files were analyzed using JLCDFM to evaluate PCB manufacturability.

The report includes checks for copper traces, pad spacing, solder mask, silkscreen, and drill holes.

[Download JLCDFM Analysis Report (PDF)](DFM%20analysis%20report_JLCDFM_GripRx_Motor_Board_2_Gerbers.zip.pdf)

## Conclusion

The GripRx Motor Board was designed in KiCad, manufactured, assembled, and integrated into the GripRx system.

The final PCB provided the hardware platform for bidirectional motor control, limit switch monitoring, force signal monitoring, and communication with the Force Sensing Board.

The manufacturing, assembly, and testing process provided valuable practical experience in embedded systems design and identified potential improvements for future hardware revisions.
