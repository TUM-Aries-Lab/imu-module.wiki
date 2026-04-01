## Steps to override an existing IMUConfig
### Step 1
Similar to adding a new IMU, the IMUConfig must be defined in a new file, for example, `imu_module.py`. Instead of defining all fields, you can use `replace` to only define the changes:
```python
# your_project/imu_configs.py
from dataclasses import replace
from imu_python.builtin_devices import BNO055

BNO055_CUSTOM = replace(BNO055, accel_range_g=16.0)
```
To modify the config of a specific sensor device, use this method:
```python
from dataclasses import replace

from imu_python.base_classes import IMUConfig
from imu_python.definitions import IMUDeviceID

def mutate_sensor(
    cfg: IMUConfig,
    device_id: IMUDeviceID,
    **changes,
) -> IMUConfig:
    """Return a new IMUConfig with modified SensorConfig for device_id."""
    dev = cfg.devices[device_id]
    new_dev = replace(dev, **changes)

    new_devices = dict(cfg.devices)
    new_devices[device_id] = new_dev

    return replace(cfg, devices=new_devices)
```
Then define the mutated config:
```python
from imu_python.base_classes import (
    IMUConfig,
    PreConfigStep,
    PreConfigStepType,
)
from imu_python.builtin_devices import BNO055
from imu_python.definitions import IMUDeviceID

BNO055_CUSTOM = mutate_sensor(
        cfg=BNO055,
        device_id=IMUDeviceID.IMU0,
        pre_config=[
            PreConfigStep(
                name="mode",
                args=("NDOF_MODE",),
                step_type=PreConfigStepType.SET,
            ),
        ],
    )
```
### Step 2
Register the changed config in your project's `pyproject.toml`:
```
[project.entry-points."imu_module.device_overrides"]
BNO055 = "your_project.imu_configs:BNO055_CUSTOM"
```

### Step 3
If you're using UV, then no additional step is required. Other tools like poetry, pip or conda might require a manual reinstall of the module (not tested).