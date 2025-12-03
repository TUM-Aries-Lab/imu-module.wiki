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



## Suggestions
```python
"""Abstract IMU base class."""

from __future__ import annotations

from abc import ABC, abstractmethod
from typing import Tuple, Optional


class IMUBase(ABC):
    """Abstract base class for an IMU device."""

    @abstractmethod
    def acceleration(self) -> Tuple[float, float, float]:
        """Return acceleration (m/s^2)."""

    @abstractmethod
    def magnetic(self) -> Tuple[float, float, float]:
        """Return magnetometer reading (microteslas)."""

    @abstractmethod
    def gyro(self) -> Tuple[float, float, float]:
        """Return gyroscope reading (rad/s)."""

```

```python
"""BNO055 IMU implementation."""

from __future__ import annotations

from typing import Tuple, Optional

from imu_python.imu_base import IMUBase


class BNO055IMU(IMUBase):
    """IMU implementation using Adafruit BNO055."""

    def __init__(self) -> None:
        import board  # Local import so tests don't require hardware
        import adafruit_bno055

        i2c = board.I2C()
        self.sensor = adafruit_bno055.BNO055_I2C(i2c)

    def acceleration(self) -> Tuple[float, float, float]:
        return tuple(self.sensor.acceleration or (0.0, 0.0, 0.0))  # type: ignore

    def magnetic(self) -> Tuple[float, float, float]:
        return tuple(self.sensor.magnetic or (0.0, 0.0, 0.0))  # type: ignore

    def gyro(self) -> Tuple[float, float, float]:
        return tuple(self.sensor.gyro or (0.0, 0.0, 0.0))  # type: ignore

```

```python
"""Mock IMU for testing."""

from __future__ import annotations

from typing import Tuple, Optional

from imu_python.imu_base import IMUBase


class FakeIMU(IMUBase):
    """Mock IMU that returns fixed test values."""

    def __init__(
        self,
        accel: Tuple[float, float, float] = (0.0, 0.0, 0.0),
        mag: Tuple[float, float, float] = (0.0, 0.0, 0.0),
        gyro: Tuple[float, float, float] = (0.0, 0.0, 0.0),

    ) -> None:
        self._accel = accel
        self._mag = mag
        self._gyro = gyro


    def acceleration(self) -> Tuple[float, float, float]:
        return self._accel

    def magnetic(self) -> Tuple[float, float, float]:
        return self._mag

    def gyro(self) -> Tuple[float, float, float]:
        return self._gyro

```

```python
from imu_python.imu_fake import FakeIMU


def test_fake_imu_values():
    imu = FakeIMU(
        accel=(1, 2, 3),
        mag=(4, 5, 6),
        gyro=(7, 8, 9),
        temp=42,
    )

    assert imu.acceleration() == (1, 2, 3)
    assert imu.magnetic() == (4, 5, 6)
    assert imu.gyro() == (7, 8, 9)
    assert imu.temperature() == 42
```