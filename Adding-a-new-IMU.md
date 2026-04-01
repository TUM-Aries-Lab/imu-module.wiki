
## Steps to add a new IMU model to the module for downstream projects:
### step 1
Add the Adafruit IMU driver to your project's dependencies.
### step 2
In your project, create a new `imu_module.py`. Define a new IMUConfig with the following fields:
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
> Note: range setting on BNO055 does not work for ranges other than the default 2000dps as of April 2026 due to a bug in the Adafruit code.

### Step 3
Add the IMUConfig to your project's `pyproject.toml`:
```
[project.entry-points."imu_module.devices"]
NEW_IMU = "your_project.imu_configs:NEW_IMU"
```
where `NEW_IMU` should be the IMU model name, also the IMUConfig name added in step 1. `your_project` is the name of your project.

### Step 4
If you're using UV, then no additional step is required. Other tools like poetry, pip or conda might require a manual reinstall of the module (not tested).
