# Test buttons and LEDs

Each motor has a FWD and a REV button. In PH/EN mode (the default), a button runs its motor
at full speed while held.

| Button | Action |
| --- | --- |
| SW1 A FWD | Motor A forward (OUT1 positive) |
| SW2 A REV | Motor A reverse (OUT2 positive) |
| SW3 B FWD | Motor B forward |
| SW4 B REV | Motor B reverse |

- The buttons need only the motor supply. A host is not required.
- On release, the motor coasts to a stop without a host, and brakes with a host connected.
- The buttons have no effect while the host holds nSLEEP (J3 pin 9) low.
- The buttons are safe to press with a host connected. A button cannot override a pin the
  host holds high: If the host holds PH high, REV runs the motor forward.
- Do not use the buttons with a motor rated below the supply voltage.

## Buttons in PWM mode (JP1 bridged)

In PWM mode the button labels do not match the motor action:

| Button held | Motor |
| --- | --- |
| None | Coasts |
| FWD (SW1 / SW3) | Brakes |
| REV (SW2 / SW4) | Runs forward (OUT1 positive) |

The buttons cannot run a motor in reverse in PWM mode. To test reverse, open JP1 (see
[Configuration](configuration.md)) or run the motor from the host.

## LEDs

| LED | Colour | Meaning |
| --- | --- | --- |
| Power | Green | Motor supply present |
| Fault | Red | A driver has shut down: Output short, overheating, or motor supply below 4.5 V |
| Motor A / B direction | Green | Forward (OUT1 positive). Brightness follows speed |
| Motor A / B direction | Red | Reverse (OUT2 positive). Brightness follows speed |

A direction LED glows faintly when an unpowered motor is turned by hand. This is normal.
