
# Power Budget

## Overview

This power budget documents the electrical power requirements of the GripRx Motor Board, developed by Team 103 for EGR 304 – Embedded Systems Design at Arizona State University.

The Motor Board controls the resistance-adjustment mechanism using a PIC18F57Q43 Curiosity Nano microcontroller, a DRV8871 H-bridge motor driver, and a DFRobot FIT0492-A DC gear motor.

The final design uses a nominal 9 V, 3 A DC power adapter. An L7805ABV-DG linear voltage regulator supplies 5 V to the microcontroller and control electronics.

The power budget was used during the design process to estimate the current consumption of the major components, evaluate the available power capacity, select an appropriate power supply, and identify potential electrical and thermal limitations.

## Power Budget Spreadsheet

### Component Power Budget

![GripRx Component Power Budget](GripRx_Power_Budget_Components.png)

**Figure 1.** Estimated current consumption of the major GripRx Motor Board components.

### Power Budget Summary

![GripRx Power Budget Summary](GripRx_Power_Budget_Summary.png)

**Figure 2.** Estimated 9 V input current, 25% safety margin, and available adapter capacity.

### Downloadable Spreadsheet

[Download the completed Power Budget Excel](GripRx_Power_Budget_Completed.xlsx)

## Power Supply Specifications

| Parameter | Value |
|---|---|
| Input Supply | 9 V DC |
| Maximum Supply Current | 3 A |
| Maximum Rated Input Power | 27 W |
| Logic Supply | 5 V DC |
| Voltage Regulator | L7805ABV-DG |
| Motor Driver | DRV8871DDAR |
| Motor | DFRobot FIT0492-A |
| Reverse-Polarity Protection | 1N5822 Schottky diode |

The maximum rated power of the adapter is calculated using:

**P = V × I**

P = 9 V × 3 A

**P = 27 W**

The 27 W value represents the maximum rated output capacity of the adapter, not the continuous power consumption of the Motor Board.

## Power Budget Table

The following table summarizes the electrical requirements of the final Motor Board. Values that depend on operating conditions are identified separately from calculated or published specifications.

| Component | Supply Voltage | Current | Power / Notes |
|---|---|---|---|
| PIC18F57Q43 Curiosity Nano | 5 V | Not experimentally quantified | Depends on operating mode and peripherals |
| DRV8871 Motor Driver | Nominal 9 V | Depends on operating state | Includes driver losses; motor current accounted for separately |
| DFRobot FIT0492-A Motor | Nominal 9 V | Load dependent | Rated current is 0.68 A at 12 V |
| L7805ABV-DG Regulator | 9 V input / 5 V output | Depends on logic load | Dissipates excess voltage as heat |
| HOME Limit Switch Circuit | 5 V | Up to 0.5 mA through R5 | Up to 2.5 mW in pull-up resistor |
| END Limit Switch Circuit | 5 V | Up to 0.5 mA through R6 | Up to 2.5 mW in pull-up resistor |
| FORCE_OK Pull-Down (R2) | Signal dependent | Up to 0.5 mA | Up to 2.5 mW at 5 V |
| Debug Button Pull-Up (R7) | 5 V | Up to 0.5 mA | Up to 2.5 mW when pressed |
| Green Power LED (D2) | 5 V | Depends on LED forward voltage | Limited by 1 kΩ resistor |
| Red Debug LED (D3) | GPIO output | Depends on LED forward voltage | Limited by 1 kΩ resistor |

The resistor currents were calculated from the schematic values. Microcontroller and motor operating currents depend on the actual operating conditions.

Capacitors are not treated as continuous DC loads because their main purpose is filtering, decoupling, and temporary energy storage.

## Motor Power Calculation

The selected DFRobot FIT0492-A motor has the following published specifications at 12 V:

| Parameter | Value |
|---|---|
| Rated Voltage | 12 V |
| No-Load Current | 0.17 A |
| Rated Current | 0.68 A |
| Locked-Rotor Current | 2.19 A |
| Published Power Rating | 5 W |

Using the rated current and voltage:

P = V × I

P = 12 V × 0.68 A

**P = 8.16 W electrical input at the rated operating point**

The calculated electrical input at the published rated operating point is 8.16 W. The manufacturer's separate 5 W rating should not be interpreted as the electrical input calculated from the listed voltage and current without further clarification of the rating.

The final GripRx Motor Board operates the motor from a nominal 9 V supply. Therefore, the published 12 V current values cannot be assumed to represent the actual current at 9 V.

The published motor specifications were used as design references. Actual motor current under different mechanical loads was not quantitatively established in this power budget.

## Motor Driver Current Regulation

The DRV8871 motor driver uses an external resistor to configure its current regulation threshold.

The schematic includes:

**R4 = 64.9 kΩ**

According to the DRV8871 datasheet:

I_TRIP = 64 / R_ILIM(kΩ)

I_TRIP = 64 / 64.9

**I_TRIP ≈ 0.986 A**

Therefore, the nominal current regulation threshold is approximately 0.99 A.

This threshold helps control motor current during high-load conditions. Actual current regulation varies with device tolerances and operating conditions.

The calculated threshold was used to evaluate the expected motor current demand during the design process. It represents a theoretical value rather than an experimentally measured current limit.

## 5 V Regulator Power Calculation

The L7805ABV-DG linear regulator converts the input supply to a regulated 5 V output.

The voltage difference is approximately:

ΔV = V_IN - V_OUT

Using the nominal 9 V supply before diode losses:

ΔV = 9 V - 5 V

**ΔV = 4 V**

The approximate power dissipated by the regulator due to its load current is:

P_DISS ≈ (V_IN - V_OUT) × I_LOAD

For an illustrative 100 mA logic load:

P_DISS ≈ 4 V × 0.100 A

**P_DISS ≈ 0.40 W**

This example excludes regulator ground current and the voltage drop across the reverse-polarity protection diode.

The actual regulator dissipation depends on the 5 V load current and the regulator input voltage.

This calculation identified regulator heating as a potential design consideration. A more efficient switching regulator could be evaluated in a future hardware revision.

## Limit Switch Power Calculation

The HOME and END limit switches use 10 kΩ pull-up resistors connected to the 5 V rail.

For each switch circuit when its contact connects the signal to ground:

I = V / R

I = 5 V / 10,000 Ω

**I = 0.0005 A = 0.5 mA**

The resistor power dissipation is:

P = V × I

P = 5 V × 0.0005 A

**P = 0.0025 W = 2.5 mW**

With both limit switches activated:

I_TOTAL = 0.5 mA + 0.5 mA

**I_TOTAL = 1.0 mA**

The total pull-up resistor dissipation is:

**P_TOTAL = 5 mW**

These currents occur when the corresponding switch contacts pull the signals LOW.

The calculations demonstrate that the limit switch circuits contribute relatively little to the overall power consumption compared with the motor.

## Safety Margin

A 25% planning margin was considered when evaluating the total expected current consumption.

I_DESIGN = 1.25 × I_EXPECTED

Using the maximum rated adapter current:

3 A = 1.25 × I_EXPECTED

I_EXPECTED = 3 A / 1.25

**I_EXPECTED = 2.4 A**

Therefore, to maintain the selected 25% planning margin, the estimated total input current should not exceed 2.4 A.

The remaining 0.6 A represents the available planning margin relative to the adapter's maximum rated current.

The expected total input current must account for motor and driver demand, regulator input current, and other board loads without double-counting the same current paths.

The selected 9 V, 3 A adapter provides nominal current capacity above the calculated motor driver current regulation threshold. However, the motor current regulation threshold is not equivalent to the total adapter input current.

The complete operating current and safety margin were not experimentally quantified.

## Application of the Power Budget

The power budget was used to support component selection and evaluate the electrical requirements of the GripRx Motor Board.

The motor was identified as the primary electrical load, while the microcontroller, LEDs, limit switches, and other control circuitry represented smaller loads.

The calculations supported the selection of the 9 V, 3 A power adapter and helped identify the importance of motor current regulation and voltage regulator power dissipation.

The selected power adapter, motor driver, and voltage regulator were retained in the final manufactured and assembled Motor Board.

During system integration, grounding and electrical noise were identified as important considerations affecting the reliability of the analog force measurements.

These observations were used to develop recommendations for Hardware V2.0, including improved grounding, motor noise suppression, and evaluation of a more efficient voltage regulator.

## Conclusions

The GripRx Motor Board uses a nominal 9 V, 3 A supply with a maximum rated capacity of 27 W.

The 5 V logic rail is generated by the L7805ABV-DG regulator, while the DRV8871 H-bridge controls the DC gear motor.

The 64.9 kΩ current-limit resistor configures the DRV8871 for an approximately 0.99 A nominal current regulation threshold.

The limit switch pull-up circuits require relatively little current compared with the motor.

The motor is rated for 12 V operation, while the final system uses a nominal 9 V supply. Consequently, its actual current consumption and mechanical performance depend on the applied voltage and operating load.

The power budget provided a useful engineering estimate for component selection, power supply sizing, and identification of potential thermal limitations.

Although the Motor Board was manufactured, assembled, and used during system integration, the complete power budget was not experimentally validated through quantitative measurements of total adapter current, motor current, logic current, and regulator temperature.

These measurements would be valuable for validating the power budget and improving future hardware revisions.

## Resources

- [GripRx Motor Board Schematic](../04-Schematic/schematic.md)
- [Texas Instruments DRV8871 Datasheet](https://www.ti.com/lit/ds/symlink/drv8871.pdf)
- [DFRobot FIT0492-A Motor Datasheet (PDF)](https://media.digikey.com/pdf/Data%20Sheets/DFRobot%20PDFs/FIT0492-A_Web.pdf)
- [Team 103 – GripRx Project](https://egr304-2026-f-103.github.io/)
- [GripRx Motor Board Power Budget — Excel Spreadsheet](GripRx_Power_Budget_Completed.xlsx)
