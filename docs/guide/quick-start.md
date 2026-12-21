# Quick start

Connect J3 to the host first, then the motors, then the motor supply.

1. With everything unpowered, connect J3 to the host (table below). One motor needs four
   wires: GND, VLOGIC, A_EN and A_PH. A second motor also needs B_EN and B_PH.
2. Connect each motor to J4 (motor A) or J5 (motor B). Fit a 100 nF capacitor across each
   motor's terminals and twist its leads (see [Connectors](connectors.md)).
3. Connect power: A battery to J1 (XT30), or a 6–30 V supply to J2 (positive to VIN+,
   negative to GND). The green power LED lights. See [Powering the board](power.md).
4. Power the host. The motors stay braked until the host sets an EN pin high.
5. Optional: Test each motor with the FWD and REV [test buttons](buttons-leds.md).

## Wiring

| J3 pin | Signal | Connection | Raspberry Pi (BCM) | ESP32 DevKit | Pico |
| --- | --- | --- | --- | --- | --- |
| 1 | GND | **(Required)** | GND (pin 6) | GND | GND |
| 2 | VLOGIC | **(Required)** | 3V3 (pin 1) | 3V3 | 3V3(OUT) |
| 3 | A_EN | **(Required)** | GPIO12 (PWM0) | GPIO25 | GP2 |
| 4 | A_PH | **(Required)** | GPIO5 | GPIO26 | GP3 |
| 5 | B_EN | (Optional) | GPIO13 (PWM1) | GPIO27 | GP4 |
| 6 | B_PH | (Optional) | GPIO6 | GPIO33 | GP5 |
| 7 | A_ISENSE | (Optional) | PinGoblin ADS1115 board | GPIO34 (ADC1) | GP26 (ADC0) |
| 8 | B_ISENSE | (Optional) | PinGoblin ADS1115 board | GPIO35 (ADC1) | GP27 (ADC1) |
| 9 | nSLEEP | (Optional) | GPIO26 | GPIO32 | GP6 |
| 10 | nFAULT | (Optional) | GPIO19 | GPIO39 | GP7 |

- **VLOGIC:** 3.3 V on a Raspberry Pi, ESP32 or Pico. Never 5 V. See
  [Choosing VLOGIC](j3-pinout.md#choosing-vlogic).
- **Motors stay braked during start-up**, whichever GPIOs are used.
- **Raspberry Pi:** Do not use GPIO2 or GPIO3 (I2C for the ADS1115 board).
- **ESP32:** Do not use GPIO0, 2, 12, 14 or 15. Use ADC1 pins for current sensing.
- **More than one board:** Give each board its own nFAULT GPIO (see
  [Daisy-chaining boards](daisy-chain.md)).

## First program

Install the library (see [Installation](../api/guide/install.md)), then:

=== "Raspberry Pi"

    ```python
    from pingoblin_motor import MotorBoard

    board = MotorBoard(a_en=12, a_ph=5, b_en=13, b_ph=6, sleep_pin=26, fault_pin=19)
    board.start_monitor(on_fault=print)        # stall and fault detection

    board.motor_a.forward(60, duration=2, wait=True)   # 60 % for 2 s, then brake
    board.motor_b.reverse(40)
    board.motor_b.speed_pc = 80                # change speed while running
    board.motor_b.coast()                      # spin down freely
    board.close()
    ```

=== "MicroPython (ESP32)"

    ```python
    from pingoblin_motor import MotorBoard

    board = MotorBoard(a_en=25, a_ph=26, b_en=27, b_ph=33, sleep_pin=32, fault_pin=39)
    board.enable_monitor(on_fault=print)

    board.motor_a.forward(60, duration=2, wait=True)   # blocks and checks faults
    board.motor_b.reverse(40)
    board.pause(1.5)                                   # waits and checks faults
    board.coast_all()
    ```

=== "MicroPython (Pico)"

    ```python
    from pingoblin_motor import MotorBoard

    board = MotorBoard(a_en=2, a_ph=3, b_en=4, b_ph=5, sleep_pin=6, fault_pin=7)
    board.enable_monitor(on_fault=print)
    board.motor_a.forward(60, duration=2, wait=True)
    ```

On a Raspberry Pi the motors make an audible whine at the default PWM frequency (1 kHz). For
silent operation, enable hardware PWM: See [PWM frequency](../api/guide/concepts.md#pwm-frequency).
