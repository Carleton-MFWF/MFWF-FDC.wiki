# Body Angular Rates

## Description
The body angular rates otherwise known as the body angular velocity simply defines the rotational motion of the flyer while in-flight. This is basically the implementation of "moment" equation of motion.

## Limitations & Assumptions
The body frame of the flyer is currently modelled geometrically as a "cubical" block element which is not the most accurate description of geometry of flyer. Also, perfect plane of symmetry about the x, y and z axes. Both assumptions only impacts the inertia tensor matrix.

## Ports

### Inputs
 #### 1- `Aerodynamic Moments` - {M_aero(Nm)}
 #### 2- `Mass moments of Inertia (Inertia tensor matrix)`- {I} 
 #### 3- `Angular velocity` - {angVel_in(rad/s)}

### Outputs
 #### 1- `body angular velocity` - {angVel_out(rad/s)}
 #### 2- `Angular acceleration` -{angAccel(rad/s^2)}

## Constants
####  1- `Mass moment of inertia` - {I}


## Theory
Newton's 2nd law (aircraft) equations of motion. 

## Future Work
The following assumptions should be modified in the body angular rates:
1. The inertia tensor matrix should be re-estimated, assuming perfect plant of symmetry about the x and z only.  
