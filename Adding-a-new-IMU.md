
## Steps to add a new IMU model to the module for downstream projects:
In your project, create a new imu_module.py. Define a new IMUConfig with the following fields:
> `devices`: a dict of `IMUDeviceID` to `SensorConfig`. `IMUDeviceID` is an enum that defines the device ID on the IMU, with `IMU0` and `IMU1` being the two defined entries. `SensorConfig` contains information of the sensor device within the IMU:

>>  `name`: name of the sensor

>>  `addresses`: list of possible I2C addresses

>>  `library`: Module import path for the driver.

>>  `module_class`: Name of the class inside the module above.

>>  `param_names`: Name of the I2C parameter in the constructor of the above class, defined as `IMUParamNames(i2c="__", address="__")`.

>>  Optional fields:

>>  ```constants_module```: Location of the constants/enums (if any) for the PreconfigStep. Can be left out if location is same as library.

>>  ```pre_config```: List of pre-configuration steps to initialize/calibrate the IMU. A step can be a functional call from the IMU library, an IMU's attribute assignment, or a function call from the Python library.

> `roles`: dict of `IMUSensorTypes` to `IMUDeviceID`. `IMUSensorTypes` is a `StrEnum` with `accel`, `gyro`, and `mag` entries. `IMUDeviceID` is the device ID defined in `devices`.

> `accel_range_g`: a float representing the accelerometer range in G.

> `gyro_range_dps`: a float representing the gyroscope range in degrees per second.

> ```filter_config```: Config data for the Madgwick filter in the form of a `FilterConfig` instance, which contains a gain value for the IMU filter(Default value is 0.05) and a data frequency.


 An example of a valid IMUConfig definition:
```python
LSM6DSOX_LIS3MDL = IMUConfig(
    devices={
        IMUDeviceID.IMU0: SensorConfig(
            name="LSM6DSOX",
            addresses=[0x6A, 0x6B],
            library="adafruit_lsm6ds.lsm6dsox",
            module_class="LSM6DSOX",
            param_names=IMUParamNames(i2c="i2c_bus", address="address"),
            constants_module="adafruit_lsm6ds",
            pre_config=[
                PreConfigStep(
                    name="accelerometer_range",
                    args=("AccelRange.RANGE_4G",),
                    step_type=PreConfigStepType.SET,
                ),
                PreConfigStep(
                    name="gyro_range",
                    args=("GyroRange.RANGE_500_DPS",),
                    step_type=PreConfigStepType.SET,
                ),
                PreConfigStep(
                    name="accelerometer_data_rate",
                    args=("Rate.RATE_416_HZ",),
                    step_type=PreConfigStepType.SET,
                ),
                PreConfigStep(
                    name="gyro_data_rate",
                    args=("Rate.RATE_416_HZ",),
                    step_type=PreConfigStepType.SET,
                ),
            ],
        ),
        IMUDeviceID.IMU1: SensorConfig(
            name="LIS3MDL",
            addresses=[0x1C, 0x1E],
            library="adafruit_lis3mdl",
            module_class="LIS3MDL",
            param_names=IMUParamNames(i2c="i2c_bus", address="address"),
            pre_config=[
                PreConfigStep(
                    name="range",
                    args=("Range.RANGE_4_GAUSS",),
                    step_type=PreConfigStepType.SET,
                ),
                PreConfigStep(
                    name="data_rate",
                    args=("Rate.RATE_40_HZ",),
                    step_type=PreConfigStepType.SET,
                ),
            ],
        ),
    },
    roles={
        IMUSensorTypes.accel: IMUDeviceID.IMU0,
        IMUSensorTypes.gyro: IMUDeviceID.IMU0,
        IMUSensorTypes.mag: IMUDeviceID.IMU1,
    },
    accel_range_g=4.0,
    gyro_range_dps=500.0,
    filter_config=FilterConfig(freq_hz=104.0, gain=0.000573),
)
```
> Note: setting ranges on BNO055 does not work. Upon further inspection of the Adafruit driver code, I noticed that the gyro reading is using a fixed scale of 0.001090830782496456, which is equal to pi / 16 / 180. This means that the code assumes a constant LSB/dps of 16 , which is wrong for ranges that are not the default 2000 dps. As a result, the readings we observe is 'scaled up' with a factor of around 4 when the range is set to 500 dps.
Intuitively, the problem could be mitigated by applying a division by a constant scale. But because this problem is only observed with the BNO055, the fix would be very ugly. I think for now, it's best to leave it at 2000 dps.
