---
hide:
  - navigation
---

# PinGoblin DRV8874 Dual DC Motor Driver

![PinGoblin DRV8874, angled view of the top side](images/pingoblin-drv8874-3d.png)

The PinGoblin DRV8874 drives two brushed DC motors in both directions from a Raspberry Pi,
ESP32, Raspberry Pi Pico or any other 3.3 V or 5 V microcontroller. It runs from a 6–30 V
motor supply and has current sensing, protection and test buttons.

<div class="grid cards" markdown>

-   **[User Guide](guide/index.md)**

    ---

    Specifications, safety, wiring, the J3 pinout, current sensing, the PMODE jumper and
    troubleshooting.

-   **[API](api/index.md)**

    ---

    The `pingoblin_motor` library for the Raspberry Pi and for MicroPython (ESP32 and Pico).

</div>

## Example

=== "Raspberry Pi"

    ```python
    from pingoblin_motor import MotorBoard

    board = MotorBoard(a_en=12, a_ph=5, b_en=13, b_ph=6, sleep_pin=26, fault_pin=19)
    board.start_monitor()                              # stall and fault detection
    board.motor_a.forward(60, duration=2, wait=True)   # 60 % for 2 s, then brake
    board.close()
    ```

=== "MicroPython (ESP32)"

    ```python
    from pingoblin_motor import MotorBoard

    board = MotorBoard(a_en=25, a_ph=26, b_en=27, b_ph=33, sleep_pin=32, fault_pin=39)
    board.enable_monitor(on_fault=print)
    board.motor_a.forward(60, duration=2, wait=True)
    ```

Source code and issue tracker: [GitHub](https://github.com/PinGoblin/DRV8874). Released under
the MIT licence.
