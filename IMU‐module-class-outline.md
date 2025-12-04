![UMLClassDiagram](https://apollon.ase.in.tum.de/api/diagrams/pZVH5kd4SFE7ERaNXdIE?type=svg)
```python
#abstract imu class
class IMUSensor(ABC):
  def setup(self):
  def read(self) -> IMUData:
  def close(self):
  def config(self, IMUConfig) -> bool:
```
```python
#implementations of specific models
class IMUBNO055(IMUSensor):
#implements all methods from IMUSensor
```
```python
class IMUType(Enum):
  BNO055 = 1
  ...
```
```python
# create and return the specified IMU object
class IMUFactory:
  def create(IMUTYPE, i2c)
```
```python
# manage IMU data (make it thread-safe?)
class sensorManager:
  def start():
  def stop():
  def get_data():
```
```python
# Container for all IMU sensor readings
@dataclass
class IMUData
```
```python
# more dataclasses for different data formats
```
```python
# config data containing address, frequency, etc.
@dataclass
class IMUConfig

```

In main program:
1. create/mock i2c
2. create imu ```imu = IMUFactory.create(IMUType.BNO055, i2c)```
3. create sensor_manager ```sensor_manager = SensorManager(imu)```
4. start manager ```sensor_manager.start()```
5. data stream loop example ```data = sensor_manager.get_data()```

```python

def scan():
    while not i2c.try_lock():
        pass
    devices = i2c.scan()
    i2c.unlock()
    return devices

devices = scan()
print("I2C devices:", [hex(d) for d in devices])
```
