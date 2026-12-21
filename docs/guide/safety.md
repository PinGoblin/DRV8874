# Important safety information

Read these before connecting power.

!!! danger "Never connect the motor supply voltage (6–30 V) to the J3 header"
    J3 is for logic signals only. The motor supply on any J3 pin will destroy the host and
    the drivers.

- **Do not exceed 30 V on the motor supply, including supply tolerance.** A supply labelled
  30 V can measure higher: Check it with a meter. A higher supply, such as a 36 V battery,
  damages the board and blows the fuse (F1).
- **VLOGIC must equal the host's GPIO voltage.** Use the host's 3.3 V pin on a Raspberry Pi,
  ESP32 or Pico, never its 5 V pin: 5 V on VLOGIC damages a 3.3 V host's GPIO pins. See
  [Choosing VLOGIC](j3-pinout.md#choosing-vlogic).
- **Connect GND between the board and the host.** J3 pin 1 must go to a host GND pin.
- **Wire with the power off.** Connect and disconnect motors only with the supply off.
- **Hot surfaces.** At high currents the drivers and the board around them can exceed 60 °C.
  Allow airflow. Do not touch them while running.
- **Daisy-chaining:** The power through-terminal (J2) shares one supply between boards. Keep
  the total current through a board's terminals at or below 6 A.
- **Only connect one power source at a time to J1 and J2.** J1 and J2 are connected
  together. For example, never connect a battery to J1 and a separate power supply to J2
  at the same time. See [Powering the board](power.md).
- **Use a fused or current-limited supply.** The on-board fuse does not protect the supply
  wiring or batteries.
- **The fuse (F1) is not user-serviceable.** It opens only after a fault, such as an
  over-voltage supply. Return a board with an open fuse for repair.
