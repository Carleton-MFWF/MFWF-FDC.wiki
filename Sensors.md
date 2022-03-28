# Sensors

## Description
The sensor model simulates the installed sensors on the MFWF and adds noise and error due to sensor limitations to the flyer's controller inputs. 
The sensor model is made up two main sensors, the 9DOF inertial measurement unit (IMU) and the time of flight (ToF) sensor. 

### IMU

### ToF

## Limitations
[Assumptions or limitations of model]
## Ports

### Input
#### 6DOF.body.acceleration - Body acceleration
Acceleration of the MFWF in the body frame in three dimensions. 
Values are in m/s^2.

#### 6DOF.body.angularRate - Body angular rate
Angular rate of the MFWF in the body frame for the three axes p, q, and r. 
Values are in rad/s.

#### 6DOF.body.angularAccel - Body angular acceleration
Angular acceleration of the MFWF in the body frame for the three axes. 
Values are in rad/s^2.

#### 6DOF.inertial.position- MFWF position in inertial frame
Three dimensional position of the MFWF with respect to the inertial frame. 
Used to approximate the ToF sensor. 
Values are in m.

### Output
#### sensor_meas.x, y, z - Measured position
Measured position of MFWF in inertial frame. Values in m.

#### [port label] - port name
[port description]

#### [port label] - port name
[port description]

## Constants
### [constant name]
[constant decription]

## Theory
[Discussion of any theory used in model]

## References
[List of references]
