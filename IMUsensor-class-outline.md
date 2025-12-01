```python
#abstract imu class
class IMUSensor(ABC):
  def setup(self):
  def read(self) -> IMUData:
  def close(self):
  def config(self, IMUConfig) -> bool:

#implementations of specific models
class IMUBNO055(IMUSensor):
#implements all methods from IMUSensor

class IMUType(Enum):
  BNO044 = 1
  ...

# create the specified IMU object
class IMUFactory:
  def create(IMUTYPE, i2c)

# manage IMU data (make it thread-safe?)
class sensorManager:
  def start():
  def stop():
  def get_data():

# Container for all IMU sensor readings
@dataclass
class IMUData

# more dataclasses for different data formats

# config data containing address, frequency, etc.
@dataclass
class IMUConfig

```

In main program:
1. create/mock i2c
2. create imu ```imu = IMUFactory.create(IMUType.BNO055, i2c)```
3. create sensor_manager ```sensor_manager = SensorManager(imu)```
4. start manager ```sensor_manager.start()```


