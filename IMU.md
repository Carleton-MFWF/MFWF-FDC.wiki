# Inertial Measurement Unit (IMU)
![](img/IMU.png)
## Description
Model approximating the [SparkFun 9DoF IMU (ICM-20948) ](https://learn.sparkfun.com/tutorials/sparkfun-9dof-imu-icm-20948-breakout-hookup-guide) which will be used to determine the XY position and velocity and  the attitude and angular rates of the flyer. The model uses the IMU and Attitude and Heading Reference System (AHRS) Simulink blocks to simulate our sensor. 

## Limitations
* Currently assume IMU is located at the centre of gravity of the MFWF.
* Some sensor fusion performed by the AHRS block that may be done differently than in microcontroller code.
* Initial error in orientation at simulation start that is corrected for.

## Ports

### Input
#### `A_I` - Linear acceleration [m/s^2]
3x1 vector of linear acceleration of the MFWF in the inertial reference frame in m/s^2.

#### `w_I` - Angular velocity [rad/s]
3x1 vector of angular velocity of the MFWF in the inertial reference frame in rad/s.

#### `eulerAngles` - Euler angles [rad]
3x1 vector of Euler angles of the MFWF with respect to the inertial frame in radians. 

### Output
#### `xb_meas` - Measured position [m/s]
3x1 vector of measured position in the body frame in m.

#### `vb_meas` - Measured velocity [m/s]
3x1 vector of measured velocity in the body frame in m/s.

#### `wb_meas` - Measured angular velocity [rad/s]
3x1 vector of measured angular velocity in the body frame in rad/s.

#### `eulerAngles_meas` - Measured Euler angles [rad]
3x1 vector of measured Euler angles of the MFWF with respect to the inertial frame in radians.

## Constants
### Orientation Bias Correction
3x1 vector of Euler angles used to adjust the initial orientation error in the output of the IMU that should be zeroed from initial calibration. Will be removed in future. 

### ICM-20948 parameters
Various parameters in the Simulink IMU block from specifications of the ICM-20948 for the accelerometer, gyroscope, and magnetometer from its technical datasheet. 

## Theory
The 9DOF IMU contains an accelerometer that measures linear acceleration, a gyroscope that measures angular velocity, and a magnetometer that measures the 3-axis strength of the Earth's magnetic field. The IMU block uses the actual linear acceleration, angular velocity, and the orientation of the MFWF to determine the simulated measured accelerometer, gyroscope, and magnetometer readings. These readings from the separate sensors are combined using the AHRS block to determine the MFWF's orientation and help correct for gyroscope drift.

To determine the velocity and position of the flyer, the reading from the accelerometer is first corrected from the IMU block since additional gravitational acceleration is added and the whole vector is inverted in their implementation.  After correction, the acceleration is integrated twice using discrete integrators to find the velocity and position. Since the position is currently using dead reckoning, there is considerable drift from integration errors.


## Future Work
* Fine tuning of IMU parameters such as environment noise based on IMU sensor hardware experiments.
* Tuning error from IMU located off from centre of gravity when it becomes known from flyer setup. 
* Investigate reason for initial orientation error and large XY drift.


## References
[ICM-20948 Datasheet](https://invensense.tdk.com/download-pdf/icm-20948-datasheet/)

[IMU Simulink® block](https://www.mathworks.com/help/nav/ref/imu.html)

[AHRS Simulink® block](https://www.mathworks.com/help/nav/ref/ahrs.html)
