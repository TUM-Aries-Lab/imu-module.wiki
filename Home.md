Welcome to the imu-module wiki! This wiki documents the imu sensor module for a walk-assisting exosuit.

TODO checklist:
- [ ] remote ssh
- [ ] wiring diagram

## Hardware Specifications
## Calibration
## Installation & Wiring
* reference: https://learn.adafruit.com/adafruit-bno055-absolute-orientation-sensor/python-circuitpython
* Protocol: I2C
* Connections: 
* * Jetson 3.3V (pin 1) <--> sensor VIN
* * Board GND (pin 9) <--> sensor GND
* * Board SCL (pin 5) <--> sensor SCL
* * Board SDA (Pin 3) <--> sensor SDA
> Pin 17, 25, 28, 27 respectively for the second sensor
## Testing & Validation
