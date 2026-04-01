## Magnetometer calibration pipeline
`imu_python/calibration/calibration.py` contains the magnetometer calibration pipeline. Running the pipeline without flags will start collecting data from all connected IMUs. Steps to calibrate the magnetometers:
1. When prompted, start rotating the IMUs in all directions in a magnetic-interference-free environment. 
2. Press ctrl + C to stop collecting and start calculations.
3. For each magnetometer, a negative hard iron matrix and an inverse soft iron matrix are stored in a JSON file (default location `data/calibration/calibration.json) if the metrics are met. The metrics are logged and the rejection reasons are given.
4. A 3D interactive plot opens for each magnetometer with a randomly selected set of raw data, calibrated data with a unit sphere.

> Note: The calibration data is identified using the IMU name, IMU address index (0 for low and 1 for high), and the bus ID. Example: A BNO055 with address 0x28 connected to Jetson I2C bus 7 will have the entry name of `BNO055_0_7`. If the IMU is connected to a different bus, then the IMU must be either recalibrated or the calibration entry must be manually edited.

### Optional flags
* `-f` or `--filepath` flag followed by the path to the pre-recorded data file will perform calibration calculation using the data file. 
* `-a` or `--algorithm` followed by `"LS"` or `"MLE"` will select the corresponding ellipsoid fitting algorithm for the calibration.