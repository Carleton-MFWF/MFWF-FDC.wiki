# Angular Rates

## Description
The body angular rates otherwise known as the body angular velocity simply defines the rotational motion of the flyer while in-flight. This is basically the implementation of "moment" equation of motion [1].

## Limitations & Assumptions
The body frame of the flyer is currently modelled geometrically as a "cubical" block element which is not the most accurate description of geometry of flyer. Also, perfect plane of symmetry about the x, y and z axes. Both assumptions only impacts the inertia tensor matrix.

## Ports

### Inputs
 #### 1- `M_aero` - {Aerodynamic Moments(Nm)}
 #### 2- `momentOfInertia` - {I}
 #### 3- `angVel_in` - {Angular velocity(rad/s)}

### Outputs
 #### 1- `angVel_out` - {body angular velocity(rad/s)}
 #### 2- `angAccel` -{Angular acceleration(rad/s^2)}

## Constants
#### 1- `momentOfInertia` - {I}

## Theory
Newton's 2nd law (aircraft) equations of motion. 

## Future Work
The following assumptions should be modified in the body angular rates:
1. The inertia tensor matrix should be re-estimated, assuming perfect plane of symmetry about the x and z axis. [1]  

## References
[1] David B.Doman, Michael W.Oppenheimer, David O.Sigthorsson. Dynamics and Control of a Minimally Actuated Biomimetic Vehicle: Part II-Control. AIAA 2009-6160, AIAA Guidance, Navigation, and Control Conference, 10-13 August 2009.
