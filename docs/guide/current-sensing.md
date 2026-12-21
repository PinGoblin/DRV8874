# Current sensing and current limit

A_ISENSE and B_ISENSE output 0.45 V per amp of motor current. On a Raspberry Pi, read them
with a PinGoblin ADS1115 board. An ESP32 or Pico can use its own ADC.

\[
I_{motor} = \frac{V_{ISENSE}}{0.45\ \mathrm{V/A}}
\]

- The reading is valid only while the motor is driven. Average several samples. The library
  does this (see [Current sensing in the API](../api/guide/current-sensing.md)).
- A stalled motor reads at the current limit while the shaft is stationary. The library
  stops a motor whose reading stays above its stall threshold.

| Current limit per motor | ISENSE at the limit |
| --- | --- |
| 4.6 A (peak), fixed | 2.07 V |

- Current limiting is normal operation: The fault LED stays off and nFAULT stays high.
- A short circuit, overheating or a motor supply below 4.5 V shuts the driver down, lights
  the fault LED and pulls nFAULT low. The driver restarts when the cause clears.
- Two stalled motors draw 9.2 A, above the 5 A continuous board rating, until the drivers
  overheat and shut down. Use stall detection to stop them.

## ISENSE and motor speed

ISENSE measures current, not speed. Current follows the load torque. At a fixed supply
voltage and PWM duty, current rises as the load slows the motor:

\[
\omega = \frac{D \cdot V_{M} - I \cdot R}{K_e}
\]

where \(\omega\) is motor speed, \(D\) the PWM duty (0–1), \(V_M\) the motor supply
voltage, \(I\) the motor current, \(R\) the winding resistance and \(K_e\) the back-EMF
constant.

- **Fixed duty and supply:** Speed falls linearly from no-load speed to zero at stall
  current.
- **Different duty or supply:** The same current corresponds to a different speed.
- **No load:** The current is almost constant at any speed.

For an estimate at one fixed duty, measure the no-load speed \(\omega_0\), no-load current
\(I_0\) and stall current \(I_{stall}\) (hold the shaft for less than one second):

\[
\omega \approx \omega_0 \cdot \frac{I_{stall} - I}{I_{stall} - I_0}
\]

The estimate is limited by the 4.6 A current limit, by winding temperature (about 0.4 % per
°C) and by gearbox friction. For speed measurement or speed control, use a motor with an
encoder.
