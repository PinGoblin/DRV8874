# Configuration: PMODE jumper (JP1)

JP1 is a 2-pad solder jumper that sets the control mode for both drivers. It is supplied
open (PH/EN mode). A change takes effect at the next power-up.

| JP1 setting | Mode | Library | Details |
| --- | --- | --- | --- |
| Open (default) | PH/EN | `mode="ph_en"` | [PH/EN mode](controlling-motors.md#phen-mode-default) |
| Bridged | PWM (IN1/IN2) | `mode="pwm"` | [PWM mode](controlling-motors.md#pwm-mode-in1in2) |

## Changing the mode

1. Disconnect the motor supply and VLOGIC.
2. For PWM mode, bridge the two JP1 pads with solder.
3. To return to PH/EN mode, remove the solder with desoldering braid and check with a
   multimeter that the pads are not connected.
4. Set the mode in the library (`mode="pwm"` or `mode="ph_en"`).

!!! note "PWM mode without nSLEEP"
    If nSLEEP is not connected to the host and a motor in PWM mode does not stop at the
    4.6 A current limit, disconnect and reconnect power.
