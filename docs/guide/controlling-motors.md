# Controlling the motors

!!! info "Terms used on this page"
    - **PWM (pulse-width modulation):** The host switches a pin on and off rapidly. The
      **duty cycle**, the percentage of time the pin is on, sets the motor speed.
    - **PH (phase):** Direction input. High = forward, low = reverse.
    - **EN (enable):** Drive input. High = drive, low = brake. PWM on EN sets the speed.
    - **IN1 / IN2 (input 1 / input 2):** In PWM mode, each input controls one motor output
      (OUT1 and OUT2).
    - **nSLEEP / nFAULT:** A leading *n* means active low.

    The [Glossary](glossary.md) lists every abbreviation in this manual.

The board has two control modes, set by the [PMODE jumper JP1](configuration.md): PH/EN
mode (default) and PWM mode. The tables on this page are for motor A. Motor B uses B_EN and
B_PH (J3 pins 5 and 6).

## PH/EN mode (default)

JP1 open. **EN** turns the motor on and sets its speed with PWM. **PH** sets the direction.

| nSLEEP | A_EN (pin 3) | A_PH (pin 4) | OUT1 | OUT2 | Motor | LED |
| --- | --- | --- | --- | --- | --- | --- |
| High (default) | Low | Any | Low | Low | Brake | Off |
| High | High / PWM | High | High | Low | Forward | Green |
| High | High / PWM | Low | Low | High | Reverse | Red |
| Low | Any | Any | Open | Open | Coast (sleep) | Off |

- **Speed:** PWM on EN. The library's `speed_pc` (0–100) is the EN duty cycle.
- **Coast:** Only by sleep, which applies to both motors. The library's `coast()` brakes
  instead if the other motor is running.
- **Test buttons:** See [Test buttons and LEDs](buttons-leds.md).
- **gpiozero:** Use `PhaseEnableMotor`. Its `forward()` is this board's reverse (see
  [Direction](#direction)).

## PWM mode (IN1/IN2)

JP1 bridged. Each input drives one motor output, as on L298N and DRV8833 drivers. Each
motor can coast independently.

| nSLEEP | A_EN = IN1 (pin 3) | A_PH = IN2 (pin 4) | OUT1 | OUT2 | Motor | LED |
| --- | --- | --- | --- | --- | --- | --- |
| High (default) | Low | Low | Open | Open | Coast | Off |
| High | High | Low | High | Low | Forward | Green |
| High | Low | High | Low | High | Reverse | Red |
| High | High | High | Low | Low | Brake | Off |
| Low | Any | Any | Open | Open | Coast (sleep) | Off |

- **Speed:** See [Speed control](#speed-control).
- **Other libraries:** Code for two-input drivers works unchanged. With gpiozero's `Motor`,
  set `forward=` to J3 pin 3 (IN1) and `backward=` to J3 pin 4 (IN2).
- **Test buttons:** Not supported. See
  [Buttons in PWM mode](buttons-leds.md#buttons-in-pwm-mode-jp1-bridged).

## Speed control

The PWM duty cycle sets the speed. At 60 % duty the motor receives about 60 % of the supply
voltage.

| Mode | Forward at speed *d* | Reverse at speed *d* | Off-time | Response |
| --- | --- | --- | --- | --- |
| PH/EN (default) | PH high, EN PWM at duty *d* | PH low, EN PWM at duty *d* | Brake | Linear |
| PWM, slow decay (library default) | IN1 high, IN2 PWM at duty 1 − *d* | IN2 high, IN1 PWM at duty 1 − *d* | Brake | Linear |
| PWM, fast decay | IN1 PWM at duty *d*, IN2 low | IN2 PWM at duty *d*, IN1 low | Coast | Less torque; poor control at low duty |

Slow decay gives the best low-speed control. Most two-input motor libraries, including
gpiozero's `Motor` and Arduino `analogWrite()`, use fast decay.

### Practical limits

- **Minimum speed:** Most small motors need 10–30 % duty to start turning. Set
  `min_speed_pc` to this value.
- **PWM frequency:** 20 kHz is silent. Lower frequencies (1–5 kHz) produce an audible whine.
- **Full speed:** 100 % duty applies the full supply voltage. The current limit applies at
  any duty.

## Direction

Forward is OUT1 positive (green LED): PH high in PH/EN mode, or IN1 high and IN2 low in PWM
mode. To reverse a motor's direction, swap its leads or set `invert=True` in the library.

The library brakes for `reverse_delay` (0.1 s by default) before reversing a running motor.
Increase it for heavily loaded gearboxes.

## Sleep, emergency stop and start-up

- **Sleep / emergency stop:** nSLEEP low puts both drivers to sleep. The motors coast.
  Wake-up takes about 1 ms. nSLEEP is optional: The drivers are awake while VLOGIC is
  present.
- **Start-up:** While the host boots and after the program exits, the motors brake in PH/EN
  mode and coast in PWM mode.

## Driving the pins directly

The [library](../api/index.md) is the recommended way to use the board. The examples below
drive the pins directly in PH/EN mode. Speed runs from −1.0 (full reverse) to 1.0 (full
forward).

=== "ESP32, MicroPython"

    ```python
    from machine import Pin, PWM, ADC
    import time

    SLEEP = Pin(32, Pin.OUT, value=1)             # J3 pin 9: high = drivers awake
    A_EN = PWM(Pin(25), freq=20000, duty_u16=0)   # J3 pin 3
    A_PH = Pin(26, Pin.OUT, value=0)              # J3 pin 4
    A_SENSE = ADC(Pin(34)); A_SENSE.atten(ADC.ATTN_11DB)  # J3 pin 7
    FAULT = Pin(39, Pin.IN)                       # J3 pin 10

    def drive(en, ph, speed):
        """speed -1.0..1.0; positive = forward (PH high, OUT1 positive)."""
        ph.value(1 if speed > 0 else 0)
        en.duty_u16(int(min(abs(speed), 1.0) * 65535))

    def amps(adc):
        return adc.read_uv() / 1_000_000 / 0.45    # 0.45 V per amp

    drive(A_EN, A_PH, 0.6)
    for _ in range(30):
        a = amps(A_SENSE)
        print("Motor A: %.2f A  fault: %s" % (a, FAULT.value() == 0))
        if a > 3.7:              # 80 % of the 4.6 A current limit
            print("Stall: stopping")
            break
        time.sleep(0.1)
    drive(A_EN, A_PH, 0)         # EN low = brake
    ```

=== "Raspberry Pi, gpiozero"

    ```python
    from gpiozero import PhaseEnableMotor, DigitalInputDevice, DigitalOutputDevice
    from time import sleep

    wake = DigitalOutputDevice(26, initial_value=True)   # J3 pin 9: high = drivers awake
    motor_a = PhaseEnableMotor(phase=5, enable=12)   # J3 pins 4, 3
    motor_b = PhaseEnableMotor(phase=6, enable=13)   # J3 pins 6, 5
    motor_a.enable_device.frequency = 1000           # software PWM
    motor_b.enable_device.frequency = 1000
    fault = DigitalInputDevice(19, pull_up=None, active_state=False)  # J3 pin 10

    # gpiozero's forward() drives PH low, which is reverse on this board.
    motor_a.backward(0.5)   # forward (OUT1 positive, green LED)
    motor_b.forward(0.75)   # reverse (OUT2 positive, red LED)
    sleep(2)
    print("Fault:", fault.is_active)
    motor_a.stop()   # brake
    motor_b.stop()
    ```

    gpiozero uses 1 kHz software PWM, which produces an audible whine. For 20 kHz, use
    hardware PWM on GPIO12 and GPIO13.
