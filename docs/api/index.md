# API

`pingoblin_motor` controls the PinGoblin DRV8874 from Python. Both versions have the same
classes and methods:

| Version | Runs on | Install |
| --- | --- | --- |
| Raspberry Pi package (`python/`) | Raspberry Pi with Python 3.8+ and gpiozero (Pi 5 supported) | `pip install ".[pi]"` |
| MicroPython module (`micropython/`) | ESP32, Raspberry Pi Pico / Pico 2, MicroPython 1.20+ | `mpremote mip install github:PinGoblin/DRV8874/micropython` |

```python
from pingoblin_motor import MotorBoard

board = MotorBoard(a_en=12, a_ph=5, b_en=13, b_ph=6, sleep_pin=26, fault_pin=19)
board.start_monitor()                              # Pi; on MicroPython: enable_monitor()

board.motor_a.forward(60, duration=2, wait=True)   # 60 % for 2 s, then brake
board.motor_b.reverse(40)
board.motor_b.speed_pc = 80                        # change speed while running
board.motor_b.coast()                              # spin down freely
board.close()
```

## Guide

- [Installation](guide/install.md)
- [Concepts](guide/concepts.md): Boards, motors, speed, braking and coasting, PWM frequency
- [Faults and stall detection](guide/faults.md)
- [Current sensing](guide/current-sensing.md)
- [Daisy-chained boards](guide/daisy-chain.md)
- [MicroPython notes](guide/micropython.md)
- [Testing without hardware](guide/testing.md)

## Reference

The main classes are [`MotorBoard`][pingoblin_motor.board.MotorBoard],
[`Motor`][pingoblin_motor.motor.Motor] and [`MotorChain`][pingoblin_motor.chain.MotorChain],
all importable from `pingoblin_motor`. See also the
[MicroPython reference](reference/micropython.md).
