Welcome to the imu-module wiki! This wiki documents the imu sensor module for a walk-assisting exosuit.

Note for switching between github users (repo specific) on Jetson:
> Run the script that changes the user for the repo:
> ```bash
> ~/lower_exosuit/bin/git-profile
> ```
> then type in the first name of the user (all lowercase) and press Enter.
> If it shows your username and email, you're all set!


## Hardware Specifications
* BNO055 [product](https://www.adafruit.com/product/4646) [document](https://learn.adafruit.com/adafruit-bno055-absolute-orientation-sensor/python-circuitpython)
* LSM6DSOX+LIS3MDL [product](https://www.adafruit.com/product/4517) [document](https://learn.adafruit.com/st-9-dof-combo/python-circuitpython)

* Shared port hub [product](https://www.adafruit.com/product/5625?srsltid=AfmBOorK1RN1XpGRlesrzao01mcaIpspNtnXmak6N5uhRG8UeOcQmThY)
* QT to QT cable [product](https://www.adafruit.com/product/4210)
* QT to male headers [product](https://www.adafruit.com/product/4209) (blue SDA, yellow SCL)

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
