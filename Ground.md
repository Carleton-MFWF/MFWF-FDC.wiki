# Ground
## Description
This section simply describes addition of ground to the rigid body model to prevent the descent of the flyer at take-off. 

## Limitations & Assumptions
No specific limitations are applicable to this subsystem.  

## Ports

### Inputs
 #### `Ab` - body acceleration [rad/s\^2]
 #### `R_I_B`- rotation matrix from inertial frame to body frame
 #### `R_B_I`- rotation matrix from body frame to inertial frame
 #### `inertialPosition` - Position of flyer in inertial frame
 #### `Vb`- Rigid Body Velocity

### Outputs
 #### `Ab'` - Rigid Body Acceleration [rad/s]
 #### `Vb'`- Rigid Body Velocity
 
## Constants
Not applicable

## Theory
Newton's 2nd law equations of motion. 

## Future Work
None required for this block.