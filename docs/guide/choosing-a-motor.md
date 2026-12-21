# Choosing a motor

The board suits brushed DC motors that draw up to 2.5 A continuously. Each motor is limited
to 4.6 A (peak), and the board to 5 A continuous. A motor that needs more current runs with
reduced torque.

Check two figures on the motor's datasheet: **Stall current** and **rated voltage**.

## Current

| Stall current at the voltage used | Result on this board |
| --- | --- |
| Up to 4.2 A | Full performance |
| 4.2–9 A | Good. Torque is limited only near stall |
| 9–35 A | Light loads only. Torque is limited to about 13–50 % of stall torque |
| Above 35 A, or no-load current above 2.5 A | Not suitable |

Share of stall torque available at the current limit:

\[
\frac{4.6\,\text{A} - I_{no\text{-}load}}{I_{stall} - I_{no\text{-}load}}
\]

For continuous running, manufacturers recommend no more than 20–30 % of stall torque. Motors
with a stall current of 6–18 A suit the board well.

### Typical motors

| Motor type | Rated voltage | No-load current | Stall current | Suitability |
| --- | --- | --- | --- | --- |
| Small plastic gearmotor (robot wheel) | 3–10 V | About 0.07 A | About 0.25 A | Full performance |
| Slow gearhead motor | 12 V | 0.03–0.07 A | 0.35–1.7 A | Full performance |
| 37 mm metal gearmotor, 24 V | 24 V | About 0.1 A | About 3 A | Full performance |
| 37 mm metal gearmotor, 12 V | 12 V | About 0.2 A | About 5.5 A | Good |
| 130-size hobby motor | 1.5–4.5 V | About 0.25 A | Up to about 3.5 A | Full performance. Set `motor_voltage` (see below) |
| 280/300-size motor | 6 V | About 0.55 A | About 5.6 A | Good. About 80 % of stall torque available. Set `motor_voltage` above a 6 V supply |
| Large gearhead motor (high torque) | 12 V | About 0.45 A | About 18 A | Good at moderate loads (about 25 % of stall torque) |
| 380/540-size high-speed motor | 12 V | 0.6–0.8 A | 17–24 A | Light to moderate loads (about 15–25 % of stall torque) |
| 550/775-size high-power motor | 6–12 V | 1.3–4 A | 60–110 A | Not suitable |

!!! tip "Choose the higher-voltage version of a motor"
    Many motors are sold in 12 V and 24 V versions with the same speed and torque. The 24 V
    version draws half the current and delivers twice the torque at the current limit.

## Voltage

A motor rated below the supply voltage needs its PWM duty limited. For example, a 6 V motor
on a 12 V supply must not exceed 50 % duty. Set the supply voltage and each motor's rated
voltage, and the library scales 100 % speed to the correct duty:

```python
board = MotorBoard(a_en=12, a_ph=5, b_en=13, b_ph=6,
                   supply_voltage=12.0,                 # motor supply on J1/J2
                   a_options=dict(motor_voltage=6.0),   # 100 % speed = 50 % duty
                   b_options=dict(motor_voltage=12.0))  # 100 % speed = 100 % duty
```

Do not use the test buttons with a motor rated below the supply voltage.

## Stall detection

Stall detection needs a current sensor. Without one, a stalled motor draws up to 4.6 A until
it is stopped, and small gearmotors can overheat within seconds. Fit a current sensor and
set `stall_current` (see [Current sensing and current limit](current-sensing.md)), or stop
the motor with a time-out or an end-stop switch.

## Large motors and start-up

If the library reports `STALL` at every start, set `ramp_time` or raise `start_grace`.
