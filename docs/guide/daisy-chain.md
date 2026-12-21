# Daisy-chaining boards

Several boards can share one motor supply and one host.

## Power

- Connect one power source to the first board (J1 or J2), then connect J2 of each board to
  J2 of the next. Use only one power source for the whole chain: See
  [Powering the board](power.md).
- **The total current through any board's terminals must not exceed 6 A.** For more boards,
  run a separate supply lead to each group.

## Logic

- Each board needs its own EN and PH pins (J3 pins 3–6) and its **own nFAULT pin** (pin 10).
- nSLEEP (pin 9) can be shared by up to four boards on one GPIO, as a common emergency stop.
- Connect GND (pin 1) and VLOGIC (pin 2) on every board.
- One PinGoblin ADS1115 board reads the ISENSE outputs of two boards. Up to four ADS1115
  boards share one I2C bus.

!!! warning "Give every board its own nFAULT line"
    Never connect the nFAULT pins of two boards together. A shared line overloads the
    drivers' fault outputs and hides which board has the fault. The library raises an error
    if two boards are given the same `fault_pin`.

In software, manage the boards as one [`MotorChain`](../api/guide/daisy-chain.md).
