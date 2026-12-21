# MicroPython notes

The MicroPython version is one file, `micropython/pingoblin_motor.py`, for ESP32 and
Raspberry Pi Pico / Pico 2. It has the same classes and methods as the Raspberry Pi package.

## Timing

Timed runs (`duration=`), ramps and fault checks run inside `update()`. Call it in one of
three ways:

| Style | How |
| --- | --- |
| asyncio (recommended) | `asyncio.create_task(board.run_monitor())`. It calls `update()` every 20 ms |
| Blocking helpers | `motor.forward(..., duration=2, wait=True)`, `motor.wait()`, `board.pause(seconds)`. These call `update()` while they wait |
| Application loop | Call `board.update()` every 10–50 ms |

Without `update()`, a `duration=` run does not stop, a ramp does not progress and faults are
not detected.

```python
import asyncio
from pingoblin_motor import MotorBoard

board = MotorBoard(a_en=2, a_ph=3, b_en=4, b_ph=5, sleep_pin=6, fault_pin=7)
board.enable_monitor(on_fault=print)

async def main():
    asyncio.create_task(board.run_monitor())
    board.motor_a.forward(70, duration=3)
    while board.motor_a.busy:
        await asyncio.sleep(0.1)
    board.motor_a.reverse(40)
    await asyncio.sleep(2)
    board.stop_all()

asyncio.run(main())
```

## Differences from the Raspberry Pi package

| Item | Raspberry Pi | MicroPython |
| --- | --- | --- |
| Timing | Background threads | `update()`, from asyncio, the blocking helpers or an application loop |
| Fault monitor | `board.start_monitor()` | `board.enable_monitor()` and `update()` |
| PWM | Software 1 kHz by default; hardware 20 kHz optional | Hardware PWM on any pin, 20 kHz by default (`pwm_freq=`) |
| Enum-like names | `FaultType.STALL` is an `Enum` | `FaultType.STALL` is a string (`"stall"`) |
| Current sensing | ADS1115 board (`pingoblin_ads1115` library) | ADS1115 board (`ads1115` module) or the built-in ADC (`ADCChannel`) |
| Pin access | `backend=` (gpiozero or mock) | `pins=` (`MachinePins` or `MockPins`) |
| Fault history | Last 1000 | Last 50 (`monitor.max_history`) |
| `decel_time` | Always applied | Applied only while `update()` runs (called within the last 200 ms) |

Full API: See the [MicroPython reference](../reference/micropython.md).
