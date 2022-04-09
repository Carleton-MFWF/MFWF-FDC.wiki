## Description
This section simply describes the implementation of force equation, to ensure translation of the flyer. 

## Limitations & Assumptions
No specific limitations are applicable to this subsystem. However, corresponding changes in rigid model formulation would impact this subsystem. 

## Ports

### Inputs
 #### 1- `F_aero(N)` - {Aerodynamic Forces}
 #### 2- `mfwfMass`- {mass of flyer} 
 #### 3- `w`- {body angular rates(rad/s)} 
 #### 4- `R_I_B` - {Rotation matrix from inertial frame to body frame}
 #### 5- `Vb`- {Rigid Body Velocity} 

### Outputs
 #### 1- `Ab` - {body acceleration(rad/s)}
 
## Constants
####  1- `g` - {acceleration due to gravity}

## Theory
Newton's 2nd law equations of motion. 

## Future Work
None required for this block.