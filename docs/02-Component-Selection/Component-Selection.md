
# Component Selection – GripRx Motor Board

**Course:** EGR 304 – Embedded Systems Design  
**Team:** 103 – GripRx  
**Project:** Motor Board

## Overview

The purpose of this section is to document the evaluation and final selection of major electronic components for the GripRx Motor Board. The board uses a PIC18F57Q43 microcontroller to control a DC gear motor through an H-bridge motor driver.

The selection process considered electrical compatibility, performance, cost, power requirements, and ease of integration. All four selected major components were retained in the final design.

The major components evaluated are:

1. DC Gear Motor
2. H-Bridge Motor Driver
3. 5V Voltage Regulator
4. DC Power Supply

## 1. DC Gear Motor Selection

*Table 1: DC Gear Motor Comparison*

| Solution | Pros | Cons |
|---|---|---|
| ![DFRobot FIT0492-A](motor1.jpg)<br> **Option 1: DFRobot FIT0492-A** <br> **Price:** $11.90 each <br> **Voltage:** 12V <br> **Speed:** 50 RPM no-load <br> **Rated torque:** 9 kg-cm <br> **Rated current:** 0.68A <br> **Stall current:** 2.19A <br> [Product Link](https://www.dfrobot.com/product-1471.html) | - Lowest price among the compared motors <br> - High rated torque for a geared motor <br> - Low rotational speed suitable for controlled gripping <br> - Metal gearbox for mechanical durability | - Requires a 12V supply for rated performance <br> - Stall current exceeds the original 1A current-limit target <br> - Relatively heavy at 210g <br> - No integrated position encoder |
| ![Pololu 50:1 37D](motor2.jpg)<br> **Option 2: Pololu 50:1 37D** <br> **Price:** $38.95 each <br> **Voltage:** 12V <br> **Speed:** 200 RPM no-load <br> **Stall torque:** 21 kg-cm (extrapolated) <br> **Stall current:** 5.5A <br> [Product Link](https://www.pololu.com/product/4743) | - Durable metal gearbox <br> - Higher speed for faster movement <br> - Optional encoder-equipped version <br> - Detailed manufacturer specifications | - More expensive than Option 1 <br> - High stall current requires careful driver and power-supply selection <br> - Higher speed may require additional control for precise gripping <br> - Extrapolated stall torque is not a recommended continuous operating torque |
| ![Pololu 150:1 Micro](motor3.webp)<br> **Option 3: Pololu 150:1 Micro** <br> **Listed price:** $26.45 each <br> **Voltage:** 12V <br> **Speed:** 200 RPM no-load <br> **Stall torque:** approximately 2.9 kg-cm <br> **Stall current:** 0.8A <br> [Product Link](https://www.robotshop.com/products/12v-pololu-1501-micro-metal-gearmotor) | - Compact and lightweight design <br> - Lower stall current than the other two motors <br> - Metal gearbox <br> - Easier to accommodate in a small mechanism | - Much lower stall torque than the other options <br> - May not provide enough force for the gripping mechanism <br> - Higher no-load speed than Option 1 <br> - More expensive than Option 1 |

**Final Choice:** Option 1 – DFRobot FIT0492-A Metal DC Gear Motor.

**Rationale:** The DFRobot FIT0492-A was selected because it provides a useful combination of low output speed, substantial rated torque, and low cost. Its rated torque of 9 kg-cm, rated current of 0.68A, and no-load speed of 50 RPM made it a suitable candidate for the GripRx gripping mechanism.

Although the motor is rated for 12V, it was operated using the team's 9V power supply. Operating below its rated voltage may reduce motor speed and available torque.

The motor was retained in the final design and controlled using forward, reverse, and stop commands. Motor position was estimated using operating time, with HOME and END switches providing travel limits.

**Sources:**
- [DFRobot FIT0492-A Manufacturer Specifications](https://www.dfrobot.com/product-1471.html)
- [Pololu 50:1 Metal Gearmotor Specifications](https://www.pololu.com/product/4743)
- [Pololu 150:1 Micro Metal Gearmotor Listing](https://www.robotshop.com/products/12v-pololu-1501-micro-metal-gearmotor)

## 2. H-Bridge Motor Driver Selection

*Table 2: H-Bridge Motor Driver Comparison*

The GripRx Motor Board requires an H-bridge driver to control the direction of a brushed DC gear motor. The original selection considered PWM capability, motor supply voltage compatibility, current handling, and protection against motor startup and stall conditions.

| Solution | Pros | Cons |
|---|---|---|
| ![DRV8871DDAR](driver1.jpg)<br> **Option 1: Texas Instruments DRV8871DDAR** <br> **Approximate price:** $2.90 each <br> **Supply voltage:** 6.5–45V <br> **Peak output current:** 3.6A <br> **Package:** 8-pin HSOP <br> [Product Link](https://www.ti.com/product/DRV8871) | - Supports bidirectional brushed DC motor control <br> - Supports PWM speed control <br> - Adjustable current regulation using an external resistor <br> - Integrated overcurrent and thermal protection <br> - Relatively simple two-input interface | - Current limit must be configured correctly <br> - Thermal design limits continuous current <br> - Does not provide the same current feedback capabilities as Option 3 <br> - Current-limit setting requires verification |
| ![DRV8876PWPR](driver2.jpeg)<br> **Option 2: Texas Instruments DRV8876PWPR** <br> **Approximate price:** $1.95 each <br> **Supply voltage:** 4.5–37V <br> **Peak output current:** 3.5A <br> **Package:** 16-pin HTSSOP <br> [Product Link](https://www.ti.com/product/DRV8876) | - Lowest estimated unit price <br> - Integrated current sensing and regulation <br> - Supports PWM motor control <br> - Compatible with 3.3V and 5V logic <br> - Integrated fault protection | - More pins and control configurations <br> - Requires careful PCB layout and thermal design <br> - Additional configuration may increase circuit complexity <br> - Not a direct pin-compatible replacement for the DRV8871 |
| ![DRV8251ADDAR](driver3.jpeg)<br> **Option 3: Texas Instruments DRV8251ADDAR** <br> **Approximate price:** $2.40 each <br> **Minimum supply voltage:** 4.5V <br> **Absolute maximum supply voltage:** 50V <br> **Peak output current:** 4.1A <br> **Package:** 8-pin HSOP <br> [Product Link](https://www.ti.com/product/DRV8251A) | - Highest specified peak current among the options <br> - Integrated current sensing and regulation <br> - Current feedback may support stall detection <br> - Supports common microcontroller logic levels <br> - Integrated thermal and overcurrent protection <br> - Compact package | - Requires configuration of current regulation <br> - Thermal performance must be verified <br> - Motor current must remain within safe operating limits <br> - Requires verification of the control interface |

**Selected Component:** Option 1 – Texas Instruments DRV8871DDAR.

**Rationale:** The DRV8871DDAR was selected for the GripRx Motor Board because it supports bidirectional brushed DC motor control, PWM speed control, and adjustable current regulation using an external resistor.

The driver operates over a supply voltage range of 6.5V to 45V, making it compatible with the team's 9V DC power supply. Its integrated protection features also make it suitable for motor-control applications.

In the final implementation, the PIC18F57Q43 controlled the driver through two digital outputs, RB3 and RD1, allowing forward, reverse, and stop operations.

The DRV8871DDAR was retained in the final schematic, PCB, and assembled Motor Board.

**Sources:**
- [Texas Instruments DRV8871 Product Information](https://www.ti.com/product/DRV8871)
- [Texas Instruments DRV8876 Product Information](https://www.ti.com/product/DRV8876)
- [Texas Instruments DRV8251A Product Information](https://www.ti.com/product/DRV8251A)

## 3. Voltage Regulator Selection

*Table 3: 5V Voltage Regulator Comparison*

The GripRx Motor Board requires a regulated 5V power supply for its control and interface electronics. A voltage regulator is needed to convert the main DC power supply voltage into a stable 5V output. Three regulators were compared based on output voltage, current capacity, efficiency, thermal performance, cost, and circuit complexity.

| Solution | Pros | Cons |
|---|---|---|
| ![L7805ABV-DG](regulator1.jpeg)<br> **Option 1: STMicroelectronics L7805ABV-DG** <br> **Example unit price:** $1.62 <br> **Output voltage:** 5V <br> **Maximum rated output current:** 1.5A <br> **Maximum input voltage:** 35V <br> **Type:** Linear regulator <br> **Package:** TO-220-3 <br> [Product Link](https://www.st.com/en/power-management/l78.html) <br> [Supplier Link](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805ABV-DG/3945936) | - Simple circuit design <br> - Fixed 5V output <br> - Low switching noise because it is a linear regulator <br> - Integrated thermal and short-circuit protection <br> - Already included in the team's preliminary design <br> - Common TO-220 package | - Dissipates significant heat when input voltage is much higher than 5V <br> - May require a heatsink <br> - Lower efficiency than a switching regulator <br> - Output current capability is limited by thermal conditions |
| ![LM7805CT](regulator2.jpeg)<br> **Option 2: Texas Instruments LM7805CT/NOPB** <br> **Price:** $1.86 <br> **Output voltage:** 5V <br> **Maximum rated output current:** 1.5A <br> **Type:** Linear regulator <br> **Package:** TO-220-3 <br> [Product Link](https://www.ti.com/product/LM7800/part-details/LM7805CT/NOPB) <br> [Supplier Link](https://www.digikey.com/en/products/detail/texas-instruments/LM7805CT-NOPB/3901929) | - Simple fixed 5V regulation <br> - Integrated thermal and short-circuit protection <br> - Low switching noise <br> - Common three-terminal package <br> - Similar functionality to Option 1 | - Produces heat when stepping down from 9V or 12V <br> - May require additional cooling <br> - Lower efficiency than a buck regulator <br> - Offers limited advantages over the team's original selection |
| ![LM2596S-5.0](regulator3.jpeg)<br> **Option 3: Texas Instruments LM2596S-5.0/NOPB** <br> **Example unit price:** $8.30 <br> **Output voltage:** 5V <br> **Rated output current:** 3A <br> **Input voltage:** Up to 40V; check datasheet for required headroom <br> **Type:** Buck switching regulator <br> **Switching frequency:** 150kHz <br> **Package:** TO-263 <br> [Product Link](https://www.ti.com/product/LM2596/part-details/LM2596S-5.0/NOPB) <br> [Supplier Link](https://www.digikey.com/en/products/detail/texas-instruments/LM2596S-5-0-NOPB/334842) | - More efficient than linear regulators for large voltage reductions <br> - Reduced power dissipation at moderate and high load currents <br> - Higher rated output current <br> - Integrated thermal and current-limit protection <br> - Suitable for generating 5V from a higher DC voltage | - Requires an external inductor, diode, and capacitors <br> - More complex PCB layout <br> - Produces switching noise <br> - Higher total circuit complexity and component count <br> - Must be laid out carefully to minimize electrical noise |

**Final Choice:** Option 1 – STMicroelectronics L7805ABV-DG.

**Rationale:** The STMicroelectronics L7805ABV-DG was selected because it provides a simple method of generating a regulated 5V supply. Its fixed output voltage, integrated protection features, and straightforward circuit requirements make it a practical choice for the GripRx Motor Board.

The regulator converts the 9V input into a regulated 5V supply. Linear regulators dissipate power approximately according to the following equation:

P = (Vin - Vout) x Iout

For example, with a 9V input, 5V output, and 0.5A load:

P = (9V - 5V) x 0.5A = 2W

This example demonstrates the importance of considering heat dissipation when using a linear regulator.

The L7805ABV-DG was retained in the final Motor Board because of its simple implementation. A switching regulator remains a possible improvement for future hardware versions if greater efficiency or reduced heat dissipation is required.

**Sources:**
- [STMicroelectronics L78 Product Information](https://www.st.com/en/power-management/l78.html)
- [STMicroelectronics L78 Datasheet](https://www.st.com/resource/en/datasheet/l78.pdf)
- [Texas Instruments LM7805 Product Information](https://www.ti.com/product/LM7800/part-details/LM7805CT/NOPB)
- [Texas Instruments LM2596 Product Information](https://www.ti.com/product/LM2596/part-details/LM2596S-5.0/NOPB)
- [L7805ABV-DG Supplier Listing](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805ABV-DG/3945936)
- [LM7805CT/NOPB Supplier Listing](https://www.digikey.com/en/products/detail/texas-instruments/LM7805CT-NOPB/3901929)
- [LM2596S-5.0/NOPB Supplier Listing](https://www.digikey.com/en/products/detail/texas-instruments/LM2596S-5-0-NOPB/334842)

## 4. Power Supply Selection

*Table 4: DC Power Supply Comparison*

The GripRx Motor Board requires a DC power supply capable of powering the motor driver, DC gear motor, and 5V regulation circuitry. The selected DFRobot FIT0492-A motor is rated for 12V, while the team's original power supply proposal was a 9V, 3A adapter. Three power supply options were compared based on voltage compatibility, current capacity, power rating, cost, and ease of integration.

| Solution | Pros | Cons |
|---|---|---|
| ![9V 3A Universal Adapter](supply1.jpeg)<br> **Option 1: 9V 3A Universal DC Power Adapter – Newegg** <br> **Listed price:** $34.18 (verify current price) <br> **Output voltage:** 9V DC <br> **Maximum output current:** 3A <br> **Maximum output power:** 27W <br> **Type:** AC/DC wall adapter <br> **Connector:** Interchangeable barrel tips; verify dimensions and polarity <br> [Product Link](https://www.newegg.com/p/16J-02GJ-003H4) | - Matches the team's originally proposed 9V and 3A supply specifications <br> - Provides a nominal 27W output capacity <br> - External adapter avoids placing AC mains circuitry on the PCB <br> - Interchangeable tips provide flexibility when connecting different devices | - Output voltage is below the motor's rated 12V <br> - Motor may operate at reduced speed and torque <br> - Exact connector dimensions and polarity must be verified <br> - Higher listed cost than the other compared supplies <br> - Manufacturer datasheet has not been confirmed |
| ![Adafruit 12V 5A Supply](supply2.jpeg)<br> **Option 2: Adafruit 12V 5A Switching Power Supply** <br> **Listed price:** $24.95 <br> **Output voltage:** 12V DC <br> **Maximum output current:** 5A <br> **Maximum output power:** 60W <br> **AC input:** 110–220V <br> **Connector:** 5.5mm outer / 2.1mm inner barrel plug <br> [Product Link](https://www.adafruit.com/product/352) | - Matches the motor's rated 12V supply <br> - Provides additional current capacity for motor startup and other circuitry <br> - Fixed output voltage avoids adjustment errors <br> - External switching supply <br> - Documented product specifications and connector dimensions | - Higher listed price than Option 3 <br> - Larger supply than may be necessary <br> - Connector and polarity must match the board <br> - Additional current capacity does not replace motor current limiting <br> - The 5V regulator must be checked for heat dissipation |
| ![Adafruit Adjustable Supply](supply3.jpeg)<br> **Option 3: Adafruit Adjustable 3–12V 5A Power Supply** <br> **Listed price:** $17.50 <br> **Output voltage:** Adjustable from 3V to 12V DC <br> **Maximum rated output current:** 5A <br> **Maximum rated output power at 12V:** 60W <br> **AC input:** 100–240V <br> **Connector:** 5.5mm / 2.1mm barrel plug <br> [Product Link](https://www.adafruit.com/product/4880) | - Can be adjusted to the motor's rated 12V <br> - Useful for testing at different motor supply voltages <br> - Provides additional current capacity <br> - Lower listed price than Option 2 <br> - Suitable for laboratory development | - Adjustable voltage introduces risk of incorrect settings <br> - Voltage should be measured before connecting the board <br> - Less convenient than a fixed-voltage supply for a final product <br> - Connector and polarity must be checked <br> - Motor current regulation remains necessary |

**Selected Power Supply:** 9V DC, 3A Wall Adapter – BestCH.

**Rationale:** The GripRx Motor Board used a 9V DC power supply with a maximum output current of 3A. This supply matched the team's original power requirements and was provided by the professor.

The 9V supply powered the motor driver and provided input power to the 5V voltage regulator.

Although the selected DFRobot FIT0492-A motor is rated for 12V, it was operated at 9V. Operating below its rated voltage may reduce the motor's speed and available torque.

The maximum rated output power is calculated using:

P = V x I

P = 9V x 3A = 27W

This represents the maximum rated output capacity of the power supply, not the actual power consumed by the Motor Board.

The 9V DC, 3A wall adapter was retained in the final system.

**Sources:**
- [9V 3A Power Adapter – Newegg](https://www.newegg.com/p/16J-02GJ-003H4)
- [Adafruit 12V 5A Switching Power Supply](https://www.adafruit.com/product/352)
- [Adafruit Adjustable 3–12V 5A Power Supply](https://www.adafruit.com/product/4880)
- [Adafruit Power Supply Guide](https://learn.adafruit.com/power-supplies)

## Final Component Selection Summary

After comparing three alternatives for each major component, all four originally selected components were retained and implemented in the final GripRx Motor Board. The selections were based on electrical specifications, compatibility, cost, functionality, and suitability for the gripping mechanism.

*Table 5: Final Component Selection Summary*

| Component | Final Selection | Key Specifications | Reason for Selection |
|---|---|---|---|
| DC Gear Motor | **DFRobot FIT0492-A** | 12V DC; approximately 2.19A stall current | Provides geared motor operation for the gripping mechanism. |
| H-Bridge Motor Driver | **Texas Instruments DRV8871DDAR** | 6.5–45V supply; 3.6A peak output current; adjustable current regulation | Provides bidirectional motor control through two digital inputs. |
| 5V Voltage Regulator | **STMicroelectronics L7805ABV-DG** | Fixed 5V output; 1.5A rated output current | Provides a simple method of generating a regulated 5V supply. |
| DC Power Supply | **9V 3A DC Wall Adapter – BestCH** | 9V DC; 3A maximum output current; 27W maximum rated output power | Provides power to the motor driver and voltage regulator. |

### Overall Design Considerations

The selected components were implemented in the final GripRx Motor Board. The 9V DC power supply powered the motor driver and provided input power to the 5V linear regulator.

- **Motor Requirements:** The DFRobot FIT0492-A is rated for 12V but was operated using the team's 9V supply.

- **Motor Driver Compatibility:** The PIC18F57Q43 controlled the DRV8871DDAR through digital outputs RB3 and RD1, allowing forward, reverse, and stop operations.

- **Position Control:** Motor position was estimated using operating time, while the HOME and END switches provided travel limits.

- **Current Protection:** The DRV8871 supports adjustable current regulation. The motor's specified stall current and the driver's current-limit setting remain important considerations for future testing and hardware improvements.

- **Voltage Regulation:** The L7805ABV-DG generated the required 5V supply from the 9V input. Thermal performance remains an important consideration for future hardware revisions.

- **Power Supply Compatibility:** The Motor Board used the 9V DC, 3A wall adapter provided by the professor.

- **System Integration:** The Motor Board communicated with the Force Board through UART and monitored the FORCE_OK and FORCE_ANA signals.

- **Grounding:** During system integration, motor noise and shared ground connections affected the analog force readings. This demonstrated the importance of proper grounding and connector design.

### Conclusion

All four originally selected major components were retained in the final GripRx Motor Board: the DFRobot FIT0492-A gear motor, Texas Instruments DRV8871DDAR motor driver, STMicroelectronics L7805ABV-DG voltage regulator, and 9V 3A DC wall adapter.

These components were implemented during schematic design, PCB fabrication, assembly, programming, and system integration.

The final design provided bidirectional motor control, limit switch monitoring, force signal monitoring, and communication with the Force Board. The experience gained during testing also identified opportunities for future hardware improvements.
