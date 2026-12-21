# J3 pinout

J3 is a single row of 10 pins on the left edge of the board. Pin 1 (GND, square pad) is
nearest the test buttons.

!!! tip "Minimum wiring for one motor"
    - **J3:** 4 wires: GND, VLOGIC, A_EN and A_PH (pins 1–4).
    - **Motor supply:** 2 wires to J2, or one XT30 plug in J1.
    - **Motor:** 2 wires to J4.

    All other J3 pins are optional.

![J3 pinout. Pins 3 to 6 are A_EN/A_IN1, A_PH/A_IN2, B_EN/B_IN1 and B_PH/B_IN2: The first
name applies in PH/EN mode, the second in PWM mode.](../images/j3-pinout.svg)

| Pin | Signal | Connection | Direction | PH/EN mode (default) | PWM mode |
| --- | --- | --- | --- | --- | --- |
| 10 | nFAULT | (Optional) | Output | Low = driver fault. One GPIO per board | Same |
| 9 | nSLEEP | (Optional) | Input | Low = sleep, both motors coast. Pulled high on the board | Same |
| 8 | B_ISENSE | (Optional) | Output | Motor B current, 0.45 V/A | Same |
| 7 | A_ISENSE | (Optional) | Output | Motor A current, 0.45 V/A | Same |
| 6 | B_PH / B_IN2 | (Optional) | Input | Motor B direction | IN2, motor B |
| 5 | B_EN / B_IN1 | (Optional) | Input | Motor B on / speed (PWM) | IN1, motor B |
| 4 | A_PH / A_IN2 | **(Required)** | Input | Motor A direction | IN2, motor A |
| 3 | A_EN / A_IN1 | **(Required)** | Input | Motor A on / speed (PWM) | IN1, motor A |
| 2 | VLOGIC | **(Required)** | Power | Logic supply in, 3.0–5.25 V | Same |
| 1 | GND | **(Required)** | Power | Ground, common with the host | Same |

## Choosing VLOGIC

!!! danger "VLOGIC must equal the host's GPIO voltage"
    5 V on VLOGIC damages the GPIO pins of a 3.3 V host.

| Host | GPIO voltage | Connect VLOGIC (J3 pin 2) to |
| --- | --- | --- |
| Raspberry Pi (all models) | 3.3 V | **3V3** (header pin 1 or 17). **Never 5V** |
| ESP32 DevKit | 3.3 V | **3V3**. **Never 5V or VIN** |
| Raspberry Pi Pico | 3.3 V | **3V3(OUT)** (pin 36). **Never VBUS or VSYS** |
| 5 V Arduino (Uno, Mega, Nano) | 5 V | **5V** |
| 3.3 V Arduino-type boards (Nano 33, Due) | 3.3 V | **3.3V** |

Take VLOGIC from the host's own supply pin. Electrical details of each pin are in
[Specifications](specifications.md#logic-interface).

Signal names: **EN** = enable (on/off and PWM speed), **PH** = phase (direction),
**IN1 / IN2** = input 1 / input 2 (PWM mode), **ISENSE** = current sense output. A leading
**n** (nSLEEP, nFAULT) means the signal is active when low.

The mode is set by the [PMODE jumper](configuration.md).
