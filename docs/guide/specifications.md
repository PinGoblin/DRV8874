# Specifications

| Parameter | Value |
| --- | --- |
| Motor supply (VIN) | 6–30 V DC (30 V maximum, including supply tolerance) |
| Logic supply (VLOGIC) | Equal to the host's GPIO voltage: 3.3 V (Raspberry Pi, ESP32, Pico) or 5 V (5 V Arduino). Range 3.0–5.25 V, 12 mA max |
| Logic input high | 1.5 V min |
| Default state | Drivers awake, motors braked |
| Motor channels | 2, bidirectional |
| Continuous current per motor | 2.1 A at 25 °C, still air |
| Total board current | 5 A continuous, both motors combined |
| Current limit per motor | 4.6 A (peak), fixed |
| Current-sense output | 0.45 V per amp |
| PWM frequency | Up to 100 kHz (20 kHz recommended) |
| Driver IC | TI DRV8874 (×2) |
| Connectors | XT30 right-angle male and 5.08 mm screw terminal (power), 3.5 mm screw terminals (motors), 2.54 mm 10-pin header (logic) |
| Board size | 52.0 × 64.5 mm, 1.6 mm thick, 4-layer, 3 mm corner radius |
| Mounting | 4 × 2.7 mm holes for M2.5 screws, on a 45.0 × 57.5 mm rectangle, centres 3.5 mm from each edge |

## Logic interface

| Item | Value |
| --- | --- |
| VLOGIC current | 12 mA max |
| GPIO current | 0.5 mA max per pin; 4.7 mA while a test button drives a pin the host holds low |
| EN and PH inputs | 1 kΩ series, 10 kΩ pull-down |
| nSLEEP input | 330 Ω series, 10 kΩ pull-up to VLOGIC |
| nFAULT output | Open-drain, 10 kΩ pull-up to VLOGIC |
| ISENSE outputs | 0.45 V/A, 1 kΩ series; 2.1 V max at the current limit |

!!! note "20 kHz and animals"
    20 kHz is above human hearing but within the hearing range of dogs, cats and some other
    animals. Where this matters, use a higher PWM frequency (up to 100 kHz).
