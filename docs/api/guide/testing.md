# Testing without hardware

Both versions include mock pins and a mock current sensor for testing on any computer.

=== "Raspberry Pi package"

    ```python
    from pingoblin_motor import MockBackend, MockCurrentSensor, MotorBoard

    sensor = MockCurrentSensor()
    board = MotorBoard(a_en=12, a_ph=5, backend=MockBackend(), a_sensor=sensor)
    board.motor_a.forward(50)
    sensor.amps = 4.0          # simulates a stall
    ```

=== "MicroPython module"

    ```python
    from pingoblin_motor import MockPins, MockSensor, MotorBoard

    board = MotorBoard(a_en=1, a_ph=2, pins=MockPins(), a_sensor=MockSensor())
    ```

    The MicroPython file also runs under desktop Python.
