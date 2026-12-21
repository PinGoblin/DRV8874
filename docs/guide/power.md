# Powering the board

The board runs from **6–30 V DC**. It has two power connectors, connected in parallel:

| Connector | Type | Use |
| --- | --- | --- |
| J1 | XT30, right-angle male | Batteries and supplies with an XT30 plug |
| J2 | 5.08 mm screw terminal (pin 1 VIN+, pin 2 GND) | Wired supplies, or power out to the next board |

The supply must deliver 5 A continuously and 9.2 A peak (both motors at the current limit).

!!! danger "Only connect one power source at a time to J1 and J2"
    J1 and J2 are connected together, and so is every board in a daisy chain. Never connect
    a battery to J1 and a power supply to J2 at the same time, on this board or on any
    board in the chain.

## PinGoblin battery packs

### One pack (6.0–8.4 V)

Plug a PinGoblin QUAD or DUAL pack (from the [UPS HAT+](https://github.com/PinGoblin/UPS_HAT))
into J1. Motors rated for 12 V run at about two-thirds of their rated speed.

### Two packs in series (12.0–16.8 V)

Two packs in series give 14.4 V nominal, for 12 V motors. Join them with an XT30 series lead:

| Lead connector | Type | Connects to |
| --- | --- | --- |
| Input A | XT30 female (cable) | Pack A |
| Input B | XT30 female (cable) | Pack B |
| Output | XT30 female (cable) | J1 on the board |

Inside the lead, using 18 AWG wire:

- Input A **−** to Output **−**
- Input A **+** to Input B **−**
- Input B **+** to Output **+**

Rules for two packs:

- Use two packs of the same type (both QUAD or both DUAL), fully charged, and switch both on.
- Charge each pack separately on the UPS HAT+. Never charge through the series lead.
- If either pack switches off, the board stops: Recharge both packs.

!!! danger "Never plug the series lead into a UPS HAT+"
    The lead outputs up to 16.8 V, which destroys the UPS HAT+ (8.4 V maximum). Label the
    lead "MOTOR BOARDS ONLY – 16.8 V".

### Low battery

The board has no low-voltage cut-off. The packs switch off at 2.8 V per cell. For the
longest battery life, stop at 3.1 V per cell:

| Packs | Full | Stop at | Packs switch off at |
| --- | --- | --- | --- |
| One | 8.4 V | 6.2 V | 5.6 V |
| Two in series | 16.8 V | 12.4 V | 11.2 V |

To measure the supply voltage, connect a resistor divider to a host ADC input (for example
100 kΩ over 22 kΩ: 3.0 V at 16.8 V).

## Other batteries

Use a battery with a protection circuit (BMS), an XT30 plug and a full-charge voltage of 30 V
or less:

| Battery | Full charge | Suitable? |
| --- | --- | --- |
| 2S Li-ion / LiPo | 8.4 V | ✓ |
| 3S Li-ion / LiPo | 12.6 V | ✓ |
| 4S Li-ion / LiPo | 16.8 V | ✓ |
| 4S LiFePO4 | 14.6 V | ✓ |
| 12 V lead-acid / AGM | 13.8–14.7 V while charging | ✓ |
| 5S Li-ion / LiPo | 21.0 V | ✓ |
| 6S Li-ion / LiPo | 25.2 V | ✓ |
| 7S Li-ion / LiPo | 29.4 V | ✓ |
| 8S LiFePO4 (24 V) | 29.2 V | ✓ |
| 24 V lead-acid / AGM | 27.6–29.4 V while charging | ✓ if the charger stays at or below 30 V |
| 8S Li-ion / LiPo or more | 33.6 V or more | ✗ |

## Wired supplies

Connect plug-packs and bench supplies to J2: Positive to pin 1 (VIN+), negative to pin 2
(GND). The supply must not exceed 30 V, including its tolerance.

## Heavy loads: energy returned to the supply

A motor that slows suddenly, or is driven by its load, returns current to the supply.
Examples: A heavy vehicle slowing down, a flywheel, a weight being lowered.

| Supply | Absorbs returned current |
| --- | --- |
| Battery below full charge | ✓ |
| Fully charged battery, or a battery whose protection has stopped charging | ✗ |
| Bench supply or plug-pack | ✗ |

If the supply cannot absorb it, the supply voltage rises. Above a 24 V supply this can damage
the drivers. Small gearmotors are not affected. By default the library ramps speed
reductions down over 0.5 s (`decel_time`).

Rules for heavy loads:

- Stop with `stop()`, not by setting a low speed.
- Keep `decel_time` at 0.5 s or more.
- On a bench supply or plug-pack, use 24 V or less.
- A load that drives the motor for more than a moment (lowering a weight, driving
  downhill) needs a battery below full charge.
