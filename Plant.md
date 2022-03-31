# Plant

## Description 
The plant serves to model the Micro-Flapping-Wing-Flyer and all components relevant to its flight and control. This includes the wings and body of the flyer as well as the motor and servos.

## Limitations
The subsystems in the plant are subject to numerous simplifying assumptions that are discussed in their respective sections. 

## Ports

### Input

#### `motor_input.flapping_freq` - Commanded flapping frequency [rad/s]
Flapping frequency commanded by the controller

#### `motor_input.pitch` - Commanded pitch [deg]
MFWF pitch commanded by the controller

#### `motor_input.yaw` - Commanded yaw [deg]
MFWF yaw commanded by the controller

#### `motor_input.roll` - Commanded roll [deg]
MFWF roll commanded by the controller

### Output

#### `motor_output` - True motor speed [rad/s]
The actual motor speed of the MFWF

#### `6dof` - Bus containing 6DOF information of the MFWF
The 6DOF (6 Degrees of Freedom) bus contains all spatial information about the MFWF. The 6 degrees of freedom are (x,y,z,roll,pitch,yaw). The accelerations and velocities of these parameters are contained within the bus as well.

## Constants
Constants are described where used

## Theory
Theory is described where used

## Future Work
Future work is described where used

## References
N/A
