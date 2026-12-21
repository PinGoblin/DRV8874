# Installation

## Raspberry Pi

The package needs Python 3.8 or later and gpiozero. Install it from the repository:

```bash
git clone https://github.com/PinGoblin/DRV8874.git
cd DRV8874/python
pip install ".[pi]"              # gpiozero
pip install ".[ads1115]"         # optional: current sensing through a PinGoblin ADS1115 board
pip install rpi-hardware-pwm     # optional: silent 20 kHz hardware PWM
```

The `ads1115` option installs the [`pingoblin_ads1115`](https://pingoblin.github.io/ADS1115/)
library. For an ADS1115 board, enable I2C with `sudo raspi-config` (Interface Options → I2C).

Pin numbers are BCM GPIO numbers.

## MicroPython (ESP32, Pico)

Needs MicroPython 1.20 or later.

Install with mip:

```bash
mpremote mip install github:PinGoblin/DRV8874/micropython
```

Or copy the file:

```bash
mpremote cp micropython/pingoblin_motor.py :
```

For current sensing through a PinGoblin ADS1115 board, also install its `ads1115` module:

```bash
mpremote mip install github:PinGoblin/ADS1115/micropython
```

!!! tip "Precompile on ESP32"
    An ESP32 without PSRAM can run out of memory compiling the module. Copy a precompiled
    `.mpy` file instead:

    ```bash
    pip install mpy-cross
    mpy-cross micropython/pingoblin_motor.py      # makes pingoblin_motor.mpy
    mpremote cp micropython/pingoblin_motor.mpy :
    ```

    Use an `mpy-cross` version that matches the board's MicroPython version.
