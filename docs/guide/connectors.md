# Connectors

The board has five connectors: Two for power (see [Powering the board](power.md)), two for
motors and one logic header (J3, see [J3 pinout](j3-pinout.md)).

| Connector | Type | Pin 1 | Pin 2 | Use |
| --- | --- | --- | --- | --- |
| J1 VIN | XT30, right-angle male | GND (−) | VIN+ (+, 6–30 V) | Battery or XT30 supply in |
| J2 VIN / THRU | 5.08 mm screw terminal | VIN+ (6–30 V) | GND | Wired supply in, or power out to the next board. In parallel with J1 |
| J4 MOTOR A | 3.5 mm screw terminal | OUT1 (A1) | OUT2 (A2) | Motor A |
| J5 MOTOR B | 3.5 mm screw terminal | OUT1 (B1) | OUT2 (B2) | Motor B |
| J3 LOGIC | 2.54 mm 1×10 header | GND | VLOGIC | Host connection, see [J3 pinout](j3-pinout.md) |

If a motor turns the wrong way, swap its two wires or set the library's `invert` option.
The motor terminals take wire up to 18 AWG.

!!! tip "Reduce motor noise"
    Solder a **100 nF ceramic capacitor across the motor's terminals** (at the motor, not at
    the board) and **twist the two motor wires together**. This reduces interference with
    ADC readings, wireless signals and nearby electronics.
