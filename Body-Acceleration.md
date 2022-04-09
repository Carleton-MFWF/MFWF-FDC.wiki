# Body Acceleration
## Description
This section simply describes the implementation of force equation, to ensure translation of the flyer. 

## Limitations & Assumptions
No specific limitations are applicable to this subsystem. However, corresponding changes in rigid model formulation would impact this subsystem. 

## Ports

### Inputs
 #### `F_aero(N)` - Aerodynamic Forces
 #### `mfwfMass`- mass of flyer
 #### `w`- body angular rates(rad/s)
 #### `R_I_B` - Rotation matrix from inertial frame to body frame
 #### `Vb`- Rigid Body Velocity

### Outputs
 #### `Ab` - body acceleration(rad/s)
 
## Constants
####  `g` - acceleration due to gravity

## Theory
Newton's 2nd law equations of motion. 

## Future Work
None required for this block.