# Current sensing

The library reports motor current in amps on `motor.current`, and uses it for stall,
overload and open-load detection. See also the [User Guide](../../guide/current-sensing.md).

## PinGoblin ADS1115 board

On a Raspberry Pi, connect A_ISENSE and B_ISENSE (J3 pins 7 and 8) to a PinGoblin ADS1115
board. One ADS1115 reads two boards. Up to four ADS1115 boards share one I2C bus (addresses
0x48–0x4B).

Install the ADS1115 library (see [Installation](install.md)): `pingoblin_ads1115` on the
Raspberry Pi, or `ads1115.py` on MicroPython. Documentation:
[pingoblin.github.io/ADS1115](https://pingoblin.github.io/ADS1115/).

Set `rate=860`. The library warns if the rate is below 475 samples per second.

=== "Raspberry Pi"

    ```python
    from pingoblin_ads1115 import ADS1115
    from pingoblin_motor import MotorBoard

    adc = ADS1115(bus=1, address=0x48, rate=860)
    board = MotorBoard(a_en=12, a_ph=5, b_en=13, b_ph=6, sleep_pin=26, fault_pin=19,
                       adc=adc, a_sense_channel=0, b_sense_channel=1)
    board.motor_a.forward(70)
    print(f"{board.motor_a.current:.2f} A")
    ```

=== "MicroPython"

    ```python
    from machine import I2C, Pin
    from ads1115 import ADS1115
    from pingoblin_motor import MotorBoard

    i2c = I2C(0, sda=Pin(21), scl=Pin(22), freq=400000)   # Pico: I2C(0, sda=Pin(0), scl=Pin(1))
    adc = ADS1115(i2c, address=0x48, rate=860)
    board = MotorBoard(a_en=25, a_ph=26, b_en=27, b_ph=33, sleep_pin=32, fault_pin=39,
                       adc=adc, a_sense_channel=0, b_sense_channel=1)
    ```

The library corrects each reading for the PWM duty. Below 10 % duty, it returns the
uncorrected reading.

## The microcontroller's own ADC (MicroPython)

```python
from pingoblin_motor import ADCChannel, MotorBoard

board = MotorBoard(a_en=25, a_ph=26, b_en=27, b_ph=33, sleep_pin=32, fault_pin=39,
                   a_sensor=ADCChannel(34), b_sensor=ADCChannel(35))
```

The library averages 16 samples per reading. Readings are noisier than with the ADS1115.
On the Pico, use `ADCChannel(26, vref=3.3)`.

## Board and chain totals

`board.total_current` and `chain.total_current` are the sums of the motor currents. They
are used for the `BOARD_OVERLOAD` (5 A) and `CHAIN_OVERLOAD` (6 A) checks.
