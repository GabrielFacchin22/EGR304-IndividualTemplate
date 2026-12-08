
# Hardware V2.0

## Overview

After completing the design, manufacturing, assembly, and testing of the GripRx Motor Board, several opportunities for hardware improvement were identified.

Although the original Motor Board provided the necessary hardware for motor control and communication, system integration revealed areas that could be improved in a second hardware revision.

## 1. Improved Grounding

During system integration, the analog force measurements were affected by electrical noise and the shared ground connection between the Motor Board and Force Sensing Board.

A second hardware revision would include additional ground connections between the boards, improved ground plane routing, and better separation between high-current motor return paths and sensitive analog signal return paths.

These improvements would help reduce ground voltage differences and improve the reliability of force measurements.

## 2. Improved Ribbon Connector

The original ribbon cable connection allowed the possibility of connecting the boards in the incorrect orientation.

For Hardware V2.0, a keyed and polarized ribbon connector would be used to prevent reversed connections. Additional ground pins and clearer pin identification would also improve connection reliability.

## 3. Mechanical Limit Switches

During system testing, toggle switches were used as substitutes for the originally selected HOME and END limit switches.

A future hardware revision would use mechanical limit switches mounted directly onto the gripping mechanism. This would allow the Motor Board to automatically detect the physical travel limits without manual switch operation.

## 4. Motor Noise Suppression

The DC gear motor and H-bridge driver can introduce electrical noise into the system.

Hardware V2.0 would include improved decoupling capacitor placement, a ceramic suppression capacitor across the motor terminals, and improved routing of motor power traces.

These changes would help reduce electrical interference with the microcontroller and analog force measurement circuitry.

## 5. Improved Power Supply Protection

A future revision would include additional input protection, such as a properly rated resettable fuse and transient voltage protection.

The thermal performance of the L7805 linear voltage regulator could also be improved by evaluating a more efficient 5 V switching regulator.

These improvements would increase power efficiency and provide additional protection against electrical faults.

## Proposed Hardware Changes

| Circuit | Hardware V1.0 | Proposed Hardware V2.0 |
|---|---|---|
| Grounding | Shared ground connection | Additional ground connections and improved ground routing |
| Ribbon Connector | Non-keyed connection | Keyed and polarized connector |
| Limit Switches | Toggle switches during testing | Mechanically mounted limit switches |
| Motor Noise Suppression | Existing filtering capacitors | Additional motor suppression and improved decoupling |
| Power Protection | Reverse-polarity protection diode | Additional overcurrent and transient protection |
| Voltage Regulation | L7805 linear regulator | Evaluate a more efficient switching regulator |

## Original Schematic Reference

The following schematic drawings show the original Motor Board design and provide a reference for the proposed Hardware V2.0 improvements.

![Original Motor Board Schematic - Sheet 1](../04-Schematic/GripRx_Motor_Board_Page1.png)

**Figure 1.** Original power supply, microcontroller, grounding, and communication connector circuitry.

![Original Motor Board Schematic - Sheet 2](../04-Schematic/GripRx_Motor_Board_Page2.png)

**Figure 2.** Original motor driver, limit switch, and debugging circuitry.

## Expected Benefits

- Improved analog force measurement reliability.
- Reduced electrical noise.
- Reduced risk of incorrect cable connections.
- Automatic detection of mechanical travel limits.
- Improved electrical protection.
- Potentially improved power efficiency.
- Easier system integration and troubleshooting.

## Conclusion

The development of the GripRx Motor Board provided valuable practical experience in schematic design, PCB layout, manufacturing, soldering, embedded programming, and system integration.

The proposed Hardware V2.0 improvements are based on challenges encountered during the original project. Implementing these changes would improve the reliability, safety, and usability of the Motor Board in future versions of the GripRx system.

These improvements are proposed for a future hardware revision and have not yet been manufactured or experimentally validated.
