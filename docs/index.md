
---
title: Welcome
tags:
- GripRx
- Motor Board
- EGR 304
---

<center>
<font size="6">Gabriel Toneser Facchin</font><br>
as part of<br>
<font size="8">GripRx</font><br>
for<br>
<font size="5">Team 103</font><br>

**EGR 304 – Embedded Systems Design**

**Arizona State University – Fall 2026**

**December 2026**
</center>

## Introduction

This datasheet documents the design, development, manufacturing, assembly, programming, and testing of the Motor Board for GripRx, a team project developed in EGR 304 – Embedded Systems Design at Arizona State University.

The purpose of this document is to present the Motor Board's electrical architecture, component selection, schematic design, PCB layout, power requirements, embedded firmware, and integration with the other subsystems.

This documentation also identifies potential improvements for a future hardware revision based on challenges encountered during system integration.

## Project Summary

GripRx is a rehabilitation device designed to provide adjustable resistance for hand-grip exercises. The system is divided into three main subsystems:

- User Interface Board
- Force Sensing Board
- Motor Board

The User Interface Board allows the user to select exercise settings. The Force Sensing Board measures the applied force and communicates control and safety information. The Motor Board adjusts the resistance mechanism by controlling a DC gear motor.

The Motor Board uses a Microchip PIC18F57Q43 Curiosity Nano microcontroller to control a Texas Instruments DRV8871DDAR H-bridge driver and a DFRobot FIT0492-A DC gear motor.

The original design includes two Omron D2F-01L limit switches to detect the mechanical travel limits. Toggle switches were used as substitutes during system testing.

The final Motor Board uses a nominal 9 V, 3 A DC power supply provided by the professor, along with an L7805ABV-DG voltage regulator for the 5 V control electronics.

For more information about the complete GripRx system, including the overall system architecture, team design decisions, and integration of the three subsystems, visit our official team project website.

**[View Team 103 – GripRx Project Website](https://egr304-2026-f-103.github.io/)**

## My Contribution

My primary responsibility within Team 103 was the electrical design and development of the GripRx Motor Board.

My responsibilities included:

- Developing the Motor Board block diagram and identifying electrical connections.
- Comparing and selecting the major electrical components.
- Creating and maintaining the Bill of Materials.
- Designing the Motor Board schematic and PCB using KiCad.
- Preparing manufacturing files for PCB fabrication.
- Assembling and soldering the Motor Board components.
- Integrating the PIC18F57Q43 microcontroller with the H-bridge motor driver.
- Implementing motor direction and movement control using digital output signals.
- Implementing HOME and END limit switch functionality.
- Establishing UART communication with the Force Sensing Board.
- Implementing analog force measurement and safety monitoring.
- Developing embedded firmware using MPLAB X IDE and MCC.
- Evaluating electrical protection and power requirements.
- Supporting subsystem integration, debugging, and testing.
- Identifying potential improvements for Hardware V2.0.

The Motor Board receives commands and safety information from the Force Sensing Board and uses them to control the resistance-adjustment mechanism.

## Component Selection

The major components for the GripRx Motor Board were evaluated based on electrical specifications, cost, performance, and compatibility.

| Component | Selected Part |
|---|---|
| Microcontroller | Microchip PIC18F57Q43 Curiosity Nano |
| Motor Driver | Texas Instruments DRV8871DDAR |
| DC Gear Motor | DFRobot FIT0492-A |
| Voltage Regulator | STMicroelectronics L7805ABV-DG |
| Originally Selected Limit Switches | Omron D2F-01L |
| Power Supply | BestCH 9 V, 3 A DC wall adapter |

Toggle switches were used in place of the originally selected mechanical limit switches during system testing.

[View Component Selection](02-Component-Selection/Component-Selection.md)

## Power Budget

The GripRx Motor Board operates from a nominal 9 V DC, 3 A power supply provided by the professor.

The power supply has a maximum rated output capacity of 27 W. The L7805ABV-DG voltage regulator provides a regulated 5 V supply for the control electronics.

The power budget was developed to estimate electrical consumption, evaluate power supply capacity, and identify potential thermal limitations.

A 25% planning margin was considered when evaluating the expected current requirements.

The detailed power budget includes component specifications, motor current regulation calculations, voltage regulator power dissipation, limit switch power consumption, and design conclusions.

[View Power Budget](05-Power-Budget/Power-Budget.md)

## Final Motor Board

The Motor Board was designed in KiCad, manufactured, assembled, programmed, and used during system integration.

![Assembled GripRx Motor Board](06-PCB-Design/Assembled_PCB_Front.jpg)

**Figure 1.** Final assembled GripRx Motor Board.

The completed board integrates the microcontroller, motor driver, voltage regulator, communication connector, limit switch connections, and debugging circuitry.

## Datasheet Navigation

The following sections provide detailed documentation of the GripRx Motor Board.

| Section | Description |
|---|---|
| [Block Diagram](01-Block-Diagram/Block-Diagram.md) | Motor Board architecture, electrical connections, and subsystem interfaces. |
| [Component Selection](02-Component-Selection/Component-Selection.md) | Component comparisons, selection criteria, and microcontroller pin assignments. |
| [Bill of Materials](03-BOM/BOM.md) | Component quantities, manufacturer part numbers, and purchasing information. |
| [Schematic Design](04-Schematic/schematic.md) | Electrical schematics, circuit descriptions, and downloadable KiCad files. |
| [Power Budget](05-Power-Budget/Power-Budget.md) | Electrical power requirements, current estimates, and thermal considerations. |
| [PCB Design](06-PCB-Design/PCB-Design.md) | PCB layout, manufacturing files, design verification, and assembled board photographs. |
| [Resources](07-Code/Resources.md) | Embedded firmware documentation and downloadable MPLAB X project. |
| [Hardware V2.0](08-Hardware-V2/Hardware-V2.md) | Proposed hardware improvements based on system integration and testing. |

## Project Reflection

The development of the GripRx Motor Board provided practical experience in embedded systems design, electrical component selection, schematic development, PCB layout, manufacturing, soldering, firmware development, and system integration.

The project also demonstrated the importance of reliable communication, proper grounding, electrical noise reduction, connector orientation, and systematic debugging.

The challenges encountered during development and system integration were used to identify potential improvements for a future hardware revision.

## Project Information

| Information | Details |
|---|---|
| Student | Gabriel Toneser Facchin |
| University | Arizona State University |
| Major | Robotics |
| Course | EGR 304 – Embedded Systems Design |
| Semester | Fall 2026 |
| Team | Team 103 |
| Project | GripRx |
| Subsystem | Motor Board |

**[Team 103 – GripRx Project Website](https://egr304-2026-f-103.github.io/)**

**[Individual GitHub Repository](https://github.com/GabrielFacchin22/EGR304-IndividualTemplate)**
