# Time of Flight (ToF) Sensor

![](img/ToF.png)

## Description
A simulation model of the VL53L1X Time of Flight (ToF) sensor which determines the distance of the MFWF to the ground. 

## Limitations
* Assume a max range of 2.2 m from VL53L1X long range mode with a white background. Current implementation does not take incident angle with ground into consideration. Currently implemented with saturation block.
* Instantaneous measurements assumed.
* Assume ToF sensor located at centre of gravity. 

## Ports

### Input
#### `inertialPosition` - Inertial position [m]
3x1 vector of position of MFWF in inertial reference frame.

#### `eulerAngles` - Euler angles [rad]
3x1 vector of Euler angles of the MFWF with respect to the inertial frame in radians.

### Output
#### `z_I_meas` - Measured z [m]
Measured distance to ground.

## Constants
### `max_range`
Maximum range of the sensor.

### `t_sensor`
Sensor sample time.

## Theory

![ToF measurement](img/tof-meas.png)

Currently the model uses the actual position of the MFWF in the simulation to find the distance from the bottom of the flyer to the ground. Using the orientation and the flyer's vertical position, the sensor's distance to ground can be found using

$$Z'' = \frac{Z}{\cos{\theta}\cos{\phi}}$$

where $Z$ is the vertical position, $\theta$ is the Euler angle representing pitch, $\phi$ is the second Euler angle representing roll, and $Z`'$ is the measured distance.

Once this distance was found, it was constrained between 0 and the maximum range and then added to a random noise source due to environmental factors.

## Future work
* Hardware testing to fine tune noise settings and determine effect of ground incident angle on measurement.
* Addition of sensor offset from centre of gravity in modelling.
* Addition of noise proportional to distance from ground to simulate sensor reaching max range. 

## References
[VL53L1X datasheet](https://www.st.com/en/imaging-and-photonics-solutions/vl53l1x.html)