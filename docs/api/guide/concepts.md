# Concepts

## Object model

| Class | What it is |
| --- | --- |
| [`MotorBoard`][pingoblin_motor.board.MotorBoard] | One PinGoblin DRV8874 board: Two motors plus its nSLEEP and nFAULT lines |
| [`Motor`][pingoblin_motor.motor.Motor] | One motor channel (`board.motor_a`, `board.motor_b`, or `board["a"]`) |
| [`MotorChain`][pingoblin_motor.chain.MotorChain] | Several daisy-chained boards managed as one system, with one fault monitor |
| [`ADS1115Channel`][pingoblin_motor.sensors.ADS1115Channel] | Connects one input of a PinGoblin ADS1115 board, read with its own [`pingoblin_ads1115`](https://pingoblin.github.io/ADS1115/) library, to a motor for current sensing |
| [`FaultMonitor`][pingoblin_motor.monitor.FaultMonitor] | Detects faults. Started by `board.start_monitor()` or by `MotorChain` |
| [`Fault`][pingoblin_motor.faults.Fault], [`FaultType`][pingoblin_motor.faults.FaultType], [`FaultPolicy`][pingoblin_motor.faults.FaultPolicy], [`FaultAction`][pingoblin_motor.faults.FaultAction] | Fault records and how each motor reacts to them |
| [`GpiozeroBackend`][pingoblin_motor.backends.GpiozeroBackend], [`MockBackend`][pingoblin_motor.backends.MockBackend] | Hardware access. `MockBackend` runs without a Pi |

## Creating a board

```python
from pingoblin_motor import MotorBoard

board = MotorBoard(
    "front",                     # board name, used in "front.a"
    a_en=12, a_ph=5,             # J3 pins 3, 4
    b_en=13, b_ph=6,             # J3 pins 5, 6 (optional)
    sleep_pin=26,                # J3 pin 9 (optional; needed for coast in PH/EN mode)
    fault_pin=19,                # J3 pin 10 (optional; one GPIO per board)
    mode="ph_en",                # "ph_en" (JP1 open, default) or "pwm" (JP1 bridged)
    motor_names=("left", "right"),
    motor_options=dict(ramp_time=0.5),   # options for both motors
)
```

Several boards can share one `sleep_pin`, but each needs its own `fault_pin`. The current
limit is 4.6 A per motor, peak (`board.current_limit`).

A board is a context manager (`with MotorBoard(...) as board:`). On exit it brakes the motors
and releases the pins.

## Speed and direction

Speed is a percentage, 0–100. Direction is chosen by the method:

```python
m = board.motor_a
m.forward(60)              # 60 % forward
m.reverse(40)              # 40 % reverse
m.run(-25)                 # signed: negative = reverse, 0 = stop
m.speed_pc = 80            # change speed while running
m.start()                  # resume the last direction and speed
m.forward(50, duration=2)  # stop after 2 s (returns at once)
m.forward(50, duration=2, wait=True)   # ... and block until it stops
```

Motor options (pass in `motor_options=`, `a_options=` or `b_options=`):

| Option | Default | Meaning |
| --- | --- | --- |
| `invert` | `False` | Swap forward and reverse |
| `min_speed_pc` | `0` | Minimum non-zero speed |
| `ramp_time` | `0` | Seconds to ramp 0→100 % |
| `decel_time` | `0.5` | Minimum seconds to ramp 100→0 % when the speed is reduced. `stop()` is not affected. See [Heavy loads](../../guide/power.md#heavy-loads-energy-returned-to-the-supply) |
| `reverse_delay` | `0.1` | Brake time before reversing a running motor |
| `motor_voltage` | `None` | The motor's rated voltage. Limits PWM duty to `motor_voltage / supply_voltage`. Needs `supply_voltage=` on the board |

For example, a 6 V motor on a 12 V supply:

```python
board = MotorBoard(a_en=12, a_ph=5, supply_voltage=12.0,
                   a_options=dict(motor_voltage=6.0))
board.motor_a.forward(100)     # 50 % duty: 6 V average across the motor
```

See [Choosing a motor](../../guide/choosing-a-motor.md) for which motors suit the board.

Fault-detection options: See [Faults](faults.md). Full list: See the
[`Motor`][pingoblin_motor.motor.Motor] reference.

## Stop, brake and coast

| Call | Outputs | Effect |
| --- | --- | --- |
| `stop()` / `brake()` | Both low | Motor stops quickly |
| `coast()` | Open | Motor spins down freely |
| `board.sleep()` | Open, both motors | Both drivers sleep (near-zero current) |

In PH/EN mode, `coast()` sleeps the board only if every other motor on the same nSLEEP line
is idle. Otherwise it brakes and returns `False`. In PWM mode, each motor coasts
independently.

## PWM frequency

The Raspberry Pi default is 1 kHz software PWM on any GPIO, which produces an audible whine.
For silent 20 kHz operation, use the hardware PWM pins (GPIO12, 13, 18 or 19) for the EN
lines:

```python
from pingoblin_motor import GpiozeroBackend, MotorBoard

backend = GpiozeroBackend(hardware_pwm=True, pwm_chip=0)   # pwm_chip=2 on some Pi 5 kernels
board = MotorBoard(a_en=12, a_ph=5, b_en=13, b_ph=6, backend=backend, pwm_frequency=20000)
```

This requires `dtoverlay=pwm-2chan` in `/boot/firmware/config.txt` and the
`rpi-hardware-pwm` package. The Raspberry Pi has two hardware PWM channels: Two motors (one
board).

MicroPython boards use hardware PWM on any pin at 20 kHz by default (`pwm_freq=`).

## Thread safety (Raspberry Pi)

Motor commands are thread-safe. The fault monitor, `duration` timers and ramps run in daemon
threads. Fault handlers run on the monitor thread: Keep them short.
