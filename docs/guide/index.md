# User Guide

![PinGoblin DRV8874, angled view of the top side](../images/pingoblin-drv8874-3d.png)

The PinGoblin DRV8874 drives two brushed DC motors in both directions from any 3.3 V or 5 V
microcontroller, such as a Raspberry Pi, ESP32, Raspberry Pi Pico or Arduino.

- Two independent motor channels, 6–30 V motor supply
- Direction and speed control (PH/EN mode), or two-input PWM mode by jumper
- Current-sense output per motor (0.45 V/A)
- 4.6 A per motor (peak), 5 A continuous per board
- Overcurrent, over-temperature, reverse-polarity and surge protection, and a 12 A fuse
- Test buttons for each motor (PH/EN mode)
- Direction LEDs per motor, plus power and fault LEDs
- Power through-terminal for daisy-chaining boards
- Motors stay braked during start-up

See [Features](features.md) for the full list.

## Where to start

1. [Board overview](board-overview.md)
2. [Important safety information](safety.md)
3. [Choosing a motor](choosing-a-motor.md)
4. [Quick start](quick-start.md)
5. [Test buttons](buttons-leds.md) (PH/EN mode)
6. [Install the library](../api/guide/install.md) and run the first example

If the board does not work as expected, see [Troubleshooting](troubleshooting.md).
