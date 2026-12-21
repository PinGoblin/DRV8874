# Features

The PinGoblin DRV8874 is a dual brushed DC motor driver for 3.3 V and 5 V microcontrollers,
with a Python and MicroPython library.

## Motor drive

- **Two independent motor channels**, each with its own TI DRV8874 H-bridge, current limit
  and current-sense output.
- **4.6 A per motor (peak)**, fixed.
- **5 A continuous per board**, both motors combined.
- **Two control modes**, selected by jumper JP1: PH/EN (direction pin and PWM pin per
  motor) or PWM (IN1/IN2, with independent coast per motor).
- **PWM up to 100 kHz** (20 kHz recommended).

## Power and protection

- **6–30 V motor supply**, for 12 V and 24 V systems.
- **Reverse-polarity protection.**
- **Surge suppressor (TVS diode)** on the motor supply.
- **12 A fuse** on the motor supply.
- **Overcurrent, over-temperature and undervoltage shutdown** in each driver, with automatic
  recovery.
- **Motors stay braked during start-up.**

## Connections

- **XT30 power input** and a **5.08 mm screw terminal** for wired supplies.
- **Power through-terminal** for daisy-chaining boards from one supply. See
  [Daisy-chaining boards](daisy-chain.md).
- **3.5 mm screw terminals** for the motors.
- **10-pin 2.54 mm logic header** with series resistors on every input.
- **Any 3.3 V or 5 V host**, such as a Raspberry Pi, ESP32, Raspberry Pi Pico or Arduino.

## Feedback

- **Current-sense output per motor** (0.45 V/A). See
  [Current sensing and current limit](current-sensing.md).
- **Fault output** (nFAULT) for a short circuit, overheating or a low motor supply.

## Testing without code

- **Forward and reverse test buttons for each motor.** See
  [Test buttons and LEDs](buttons-leds.md).
- **Direction LEDs for each motor**, plus power and fault LEDs.

## Software

- **Python library for the Raspberry Pi and MicroPython library** for the ESP32 and Raspberry
  Pi Pico, with the same interface.
- **Speed control** in percent, with ramping, minimum speed and reverse delay.
- **Motor voltage limiting** for motors rated below the supply voltage. See
  [Choosing a motor](choosing-a-motor.md).
- **Fault detection**: Stall, driver shutdown, open load and overload, each with a
  configurable response (report, brake, coast or sleep).
- **Several boards from one host.**
- **Mock backend** for testing without hardware.

## Comparison

| Feature | PinGoblin DRV8874 | Typical hobby motor-driver boards |
| --- | --- | --- |
| Motor channels | 2 | Often 1 |
| Motor supply | 6–30 V | Often 10–16 V, or from 9 V |
| Current limit | 4.6 A per motor (peak) | Often none, or set by a trimmer |
| Reverse-polarity, surge and fuse protection | ✓ | Usually ✗ |
| Current-sense output | ✓ per motor | Often ✗ |
| Test buttons and direction LEDs | ✓ | Rarely |
| XT30 connector and power through-terminal | ✓ | Rarely |
| Host compatibility | Any 3.3 V or 5 V microcontroller | Often one controller family |
| Library with fault handling | Python and MicroPython | Often example code only |
