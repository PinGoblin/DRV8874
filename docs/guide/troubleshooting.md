# Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Power LED off | No supply, supply reversed, or fuse blown | Check that the battery is switched on and charged, and that the supply's positive lead goes to J2 pin 1 (VIN+). A reversed supply does not damage the board. If the fuse (F1) is blown, return the board for repair |
| Power LED on, buttons do nothing | nSLEEP held low by the host | Disconnect nSLEEP (pin 9) or drive it high |
| Buttons work, host code does nothing, fault LED never lights | VLOGIC missing | Connect J3 pin 2 to the host's 3.3 V pin (5 V only on a 5 V host) and GND to pin 1 |
| Buttons work, host code does nothing | Wrong GPIO numbers, no common GND, or EN never goes high | Check the pin mapping and the GND link. Measure EN (pin 3/5) while the code runs |
| Buttons do not work as labelled, host code works | JP1 bridged (PWM mode) | The buttons work as labelled only in PH/EN mode (JP1 open). See [Buttons in PWM mode](buttons-leds.md#buttons-in-pwm-mode-jp1-bridged) |
| A fault on one board stops motors on every board, or the library says the `fault_pin` is already used | Boards share an nFAULT line | Give each board its own nFAULT GPIO: See [Daisy-chaining boards](daisy-chain.md) |
| Motor runs in one direction only | PH not connected or not changing | Check the wiring to pin 4 (or 6). With PH unconnected, the motor runs in reverse |
| Motor turns the wrong way | Motor wires swapped | Swap the wires at J4/J5, or set the library's `invert=True` option |
| Motor is weak or slow under heavy load | Current limit (4.6 A) reached | Reduce the load, or use a motor with a lower stall current |
| Fault LED on, or library reports `DRIVER_FAULT` | Output short, driver overheated, or motor supply below 4.5 V | Check the motor wiring, allow the board to cool, or charge the battery. The motor runs on the next command once the cause is removed |
| Motor starts, stops and restarts repeatedly on a battery | Battery voltage falls below 4.5 V at start-up | Charge or replace the battery, use a higher-voltage battery, or set `ramp_time` |
| Motor stalls but no `STALL` is reported | Stall detection needs a current sensor | Fit a current sensor and set `stall_current`, or stop the motor with a time-out. See [Choosing a motor](choosing-a-motor.md#stall-detection) |
| Large motor is slow, weak or reports `STALL` under load | Motor needs more than the 4.6 A current limit | Use a motor with a lower stall current. See [Choosing a motor](choosing-a-motor.md) |
| Motor runs, then stops and restarts every few seconds | Driver overheating | Improve airflow. Keep each motor under 2.5 A and the total under 5 A continuous |
| Motor whines | PWM frequency in the audible range (Raspberry Pi default: 1 kHz) | Use 20 kHz PWM: On a Raspberry Pi, enable [hardware PWM](../api/guide/concepts.md#pwm-frequency) |
| ISENSE always reads 0 | Sampled while the motor was not driven | Read while the motor is running. Average several samples |
| Host resets when motors start | Supply voltage drop or shared ground wiring | Power the host separately, and run separate GND wires from the supply to the board and to the host |
| Library raises `MotorFaultError` | A fault stopped the motor | Follow the action in the error message, then run the motor again. See [Faults](../api/guide/faults.md) |
| Library reports `STALL` on every start | Start-up surge longer than `start_grace` | Raise `start_grace` or `stall_time`, or set `ramp_time` |
| Bench supply output rises, or a plug-pack shuts down, when a motor slows | A heavy load is returning energy to a supply that cannot absorb it | Stop with `stop()`, raise `decel_time`, or use a battery below full charge. See [Heavy loads](power.md#heavy-loads-energy-returned-to-the-supply) |
