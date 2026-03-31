
## Data Structures
A three-dimensional vector used to represent IMU reading such as acceleration and gyroscope.
```python
@dataclass
class VectorXYZ:
    """Represent a 3D vector."""

    x: float
    y: float
    z: float

    @classmethod
    def from_tuple(cls, values: tuple[float, float, float]) -> VectorXYZ:
        """Create a VectorXYZ from a 3-tuple."""
    def as_array(self) -> NDArray:
        """Return the vector as a NumPy array with shape (3,)."""
    def rotate(self, rotation_matrix: NDArray):
        """Rotate the vector using a 3x3 rotation matrix.

        :param rotation_matrix: A 3x3 rotation matrix.
        """
```
A Quaternion (w,x,y,z) to describe pose data
```python
class Quaternion:
    """Represent a Quaternion (w, x, y, z)."""

    w: float
    x: float
    y: float
    z: float

   def to_euler(self, seq: str) -> VectorXYZ:
        """Convert the Quaternion to an Euler angle (x, y, z)."""
```
IMU Data structure handled by the wrapper
```python
@dataclass(frozen=True)
class IMUDeviceData:
    """Represent sensor device data."""

    accel: VectorXYZ
    gyro: VectorXYZ
    mag: VectorXYZ | None = None
```
IMU Data structure handled by the manager
```python
@dataclass(frozen=True)
class IMUData:
    """Represent parsed IMU sensor data."""

    timestamp: float
    quat: Quaternion
    device: IMUDeviceData
```

***

## Class Outline
### Wrapper class for an IMU object
```python
class IMUWrapper:
  def __init__(self, config: IMUConfig, i2c_bus: ExtendedI2C | None):
        """Initialize the wrapper.

        :param config: IMU configuration object.
        :param i2c_bus: i2c bus this device is connected to.
        """
  # Initialize the IMU
  def reload(self):
  # Read the IMU attributes.
  def read_sensor(self, attr: str) -> VectorXYZ:
  # Return acceleration and gyro information as an IMUDeviceData
  def get_imu_data(self) -> IMUDeviceData:
```
### Configuration data passed to the wrapper
```python
# Configuration data for sensor models
@dataclass
class IMUConfig:
    """Configuration data for sensor models.

    Attributes:
        name: Name of the IMU.
        addresses: List of possible I2C addresses.
        library: Module import path for the driver.
        module_class: Name of the class inside the module.
        i2c_param: Name of the I2C parameter in the class constructor.
        constants_module: Location of the constants/enums (if any) for the PreconfigStep.
        filter_gain: Gain value for the IMU filter.
        pre_config: List of pre-configuration steps to initialize/calibrate the IMU.
    """
@dataclass
class PreConfigStep:
    """Class representing a single IMU pre-configuration step.

    Attributes:
        name: Name of the method or property to configure.
        args: Positional arguments to pass if it's a callable method.
        kwargs: Keyword arguments to pass if it's a callable method.
        step_type: PreConfigStepType.CALL for a method or .SET for a property assignment.

    """
```
### Manager for an IMU wrapper
```python
# IMU data manager
class sensorManager:
    def __init__(
        self, imu_wrapper: IMUWrapper, i2c_id: I2CBusID | None, log_data: bool = False
    ) -> None:
        """Initialize the sensor manager.

        :param imu_wrapper: IMUWrapper instance to manage
        :param i2c_id: I2C bus identifier
        :param log_data: Flag to record the IMU data
        """
  def start():
  def stop():
  def get_data():
        """Return sensor data as a IMUData object."""
  def set_rotation_matrix(rotation_matrix: NDArray):
        """Set the rotation matrix for remapping IMU axes.

        :param rotation_matrix: A 3x3 rotation matrix to apply to the IMU data.
        """
```
### Factory class that creates managers for detected IMUs
```python
class IMUFactory:
    @staticmethod
    def detect_and_create(
        i2c_id: I2CBusID | None = None, log_data: bool = False
    ) -> list[IMUManager]:
        """Automatically detect addresses and create sensor managers.

        :param i2c_id: I2C bus identifier. If None, attempt to use board.I2C().
        :return: list of SensorManager instances.
        :param log_data: Flag to record the IMU data
        """
```

***

## Steps to use the module
In main program:
1. Define i2c bus ID.
2. create a list of imu managers ```managers = IMUFactory.detect_and_create(i2c_id, log_data)``` with ```i2c_id``` being Bus ID and ```log_data``` being the flag to log recorded data.
3. Set rotation matrix if needed. ```sensor_manager.set_rotation_matrix(matrix)``` with ```matrix``` being a 3x3 rotation matrix.
4. start each manager ```sensor_manager.start()```
5. data stream loop example ```data = sensor_manager.get_data()```

```python
def main(
    log_level: str, stderr_level: str, freq: float, record_imu: bool
) -> None:
    """Run the main pipeline.

    :param log_level: The log level to use.
    :param stderr_level: The std err level to use.
    :param freq: The frequency to use.
    :param record_imu: Flag to record the IMU data
    :return: None
    """
    setup_logger(log_level=log_level, stderr_level=stderr_level)

    sensor_managers = IMUFactory.detect_and_create(
        i2c_id=I2CBusID.left, log_data=record_imu
    )
    for manager in sensor_managers:
        manager.start()
    try:
        while True:
            for manager in sensor_managers:
                data = manager.get_data()
                logger.info(f"Data for {manager}: {data.quat.to_euler(seq='xyz')}")
            time.sleep(1 / freq)
    except KeyboardInterrupt:
        for manager in sensor_managers:
            manager.stop()
```

***

## Steps to add a new IMU model to the module
In ```Devices.py```, add a new ```IMUConfig``` in Enum class ```IMUDevices``` with the following fields defined:
> ```name```: name of the model

> ```addresses```: list of possible I2C addresses

> ```library```: Module import path for the driver.

> ```module_class```: Name of the class inside the module.

> ```i2c_param```: Name of the I2C parameter in the class constructor.

> Optional fields:

> ```constants_module```: Location of the constants/enums (if any) for the PreconfigStep. Can be left out if location is same as library.

> ```filter_config```: Config data for the Madgwick filter which contains a gain value for the IMU filter(Default value is 0.05) and a data frequency.

> ```pre_config```: List of pre-configuration steps to initialize/calibrate the IMU. A step can be a functional call from the IMU library, an IMU's attribute assignment, or a function call from the Python library. An example of pre-config steps for the BNO055:
```python
        pre_config=[
            # Switch to CONFIG mode
            PreConfigStep(
                name="mode",
                args=("CONFIG_MODE",),
                step_type=PreConfigStepType.SET,
            ),
            # Wait for sensor to switch modes
            PreConfigStep(
                name="time.sleep",
                args=(0.025,),
                step_type=PreConfigStepType.CALL,
            ),
            # Set sensor ranges and bandwidths
            PreConfigStep(
                name="accel_range",
                args=("ACCEL_4G",),
                step_type=PreConfigStepType.SET,
            ),
            PreConfigStep(
                name="gyro_range",
                args=("GYRO_250_DPS",),
                step_type=PreConfigStepType.SET,
            ),
            PreConfigStep(
                name="accel_bandwidth",
                args=("ACCEL_125HZ",),
                step_type=PreConfigStepType.SET,
            ),
            PreConfigStep(
                name="gyro_bandwidth",
                args=("GYRO_116HZ",),
                step_type=PreConfigStepType.SET,
            ),
            # Wait for settings to take effect
            PreConfigStep(
                name="time.sleep",
                args=(0.025,),
                step_type=PreConfigStepType.CALL,
            ),
            # Switch to ACCGYRO mode
            PreConfigStep(
                name="mode",
                args=("ACCGYRO_MODE",),
                step_type=PreConfigStepType.SET,
            ),
        ],
```
> Note: setting ranges on BNO055 does not work. Upon further inspection of the Adafruit driver code, I noticed that the gyro reading is using a fixed scale of 0.001090830782496456, which is equal to pi / 16 / 180. This means that the code assumes a constant LSB/dps of 16 , which is wrong for ranges that are not the default 2000 dps. As a result, the readings we observe is 'scaled up' with a factor of around 4 when the range is set to 500 dps.
Intuitively, the problem could be mitigated by applying a division by a constant scale. But because this problem is only observed with the BNO055, the fix would be very ugly. I think for now, it's best to leave it at 2000 dps.

## Recording and plotting of data
### Recording
- Running ```IMUFactory.detect_and_create(i2c, log_data=True)``` will record data with the following columns:
> ```time``` in seconds

> ```gyros``` in rad/s

> ```accels``` in m/s^2

> ```mags``` in µT - **not implemented yet**

> ```quats``` pose as quaternion (w, x, y, z)
- By default, the recorded data file is saved under ```data/recordings``` with timestamp

### Plotting
running src/imu_python/data_handler/data_plotter with the argument ```--filepath``` or ```-f``` followed by the recorded data file path will render a matplot plot with **acceleration**, **gyroscope**, **magnetic** and **quaternion** plots in relation to time.
> note: In Pycharm, the plots would show up when the file is run in terminal; in VSCode, the file would need to be run in an interactive window with Jupyter instead of the terminal.