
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
    def translate(self, offset: VectorXYZ | NDArray) -> None:
        """Translate the vector by adding an offset.
        :param offset: VectorXYZ or NDArray to add to the current vector.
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
    """Wrapper class for the IMU sensors."""

    def __init__(
        self,
        config: IMUConfig,
        imu_descriptor: IMUDescriptor,
        i2c_bus_descriptor: I2CBusDescriptor,
        calibration_mode: bool = False,
    ) -> None:
        """Initialize the wrapper.

        :param config: IMU configuration object.
        :param imu_descriptor: IMUDescriptor containing IMU name and IMU index.
        :param i2c_bus_descriptor: i2c bus information this device is connected to.
        :param calibration_mode: Flag to ignore calibration requirement.
        """
  # Initialize the IMU
  def reload(self):
  # Read the IMU attributes.
  def read_sensor(self, attr: str) -> VectorXYZ | None:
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
        devices: Dictionary of device configurations.
        roles: Dictionary mapping sensor roles to device IDs.
        accel_range_g: Accelerometer range in g.
        gyro_range_dps: Gyroscope range in degrees per second.
        filter_config: Configuration for the sensor fusion filter.

    """

    devices: dict[IMUDeviceID, SensorConfig]
    roles: dict[IMUSensorTypes, IMUDeviceID]  # role → device_id
    accel_range_g: float
    gyro_range_dps: float
    filter_config: FilterConfig = field(default_factory=FilterConfig)

@dataclass
class SensorConfig:
    """Configuration data for a single sensor device.

    Attributes:
        name: Name of the sensor device.
        addresses: List of possible I2C addresses.
        library: Module import path for the driver.
        module_class: Name of the class inside the module.
        param_names: Names of the IMU constructor parameter including i2c and address.
        constants_module: Location of the constants/enums (if any) for the PreconfigStep.
        pre_config: List of pre-configuration steps to initialize/calibrate the IMU.

    """

    name: str
    addresses: list[int]
    library: str
    module_class: str
    param_names: IMUParamNames
    constants_module: str | None = None
    pre_config: list[PreConfigStep] = field(default_factory=list)

@dataclass
class PreConfigStep:
    """Class representing a single IMU pre-configuration step.

    Attributes:
        name: Name of the method or property to configure.
        args: Positional arguments to pass if it's a callable method.
        kwargs: Keyword arguments to pass if it's a callable method.
        step_type: PreConfigStepType.CALL for a method or .SET for a property assignment.

    """

    name: str
    args: tuple[Any, ...] = ()
    kwargs: dict[str, Any] = field(default_factory=dict)
    step_type: PreConfigStepType = PreConfigStepType.CALL
```
### Manager for an IMU wrapper
```python
# IMU data manager
class IMUManager:
    """Thread-safe IMU data manager."""

    def __init__(
        self,
        imu_wrapper: IMUWrapper,
        i2c_lock: Lock,
        log_data: bool = False,
        calibration_mode: bool = False,
    ) -> None:
        """Initialize the IMU manager.

        :param imu_wrapper: IMUWrapper instance to manage
        :param i2c_lock: Shared I2C lock for all managers on the bus
        :param log_data: Flag to record the IMU data
        :param calibration_mode: Flag to log data to the calibration data folder
        """
  def start():
  def stop():
  def get_data() -> IMUData | None:
        """Return sensor data as a IMUData object or None if the manager is not running, IMU hardware is disconnected, or IMU configuration is incorrect.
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
        free_threading: bool = True,
        log_data: bool = False,
        calibration_mode: bool = False,
    ) -> list[IMUManager]:
        """Automatically detect addresses on all buses defined in I2CBUSID and create sensor managers.

        :param free_threading: Flag to enable free threading.
        :param log_data: Flag to record the IMU data.
        :param calibration_mode: Flag to use calibration mode.
        :return: list of IMUManager instances.
        """
```
