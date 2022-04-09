# Rigid Body Model

## Description
The rigid body model basically enables a six degree of freedom movement of the flyer in motion. By adapting the single rigid body dynamic model, the equations of motion are implemented in SIMULINK to obtain the the position, velocity and acceleration of the flyer, using the aerodynamic forces and moment as input. This section gives an overview of the rigid body model architecture [1] [2].

## Limitations & Assumptions
The currently implemented rigid model is valid for a 2-winged micro flapping wing flyer with a wing-to-body mass ratio less than 5.6%.
The body frame of the flyer is currently modelled geometrically as a "cubical" block element.
The flyer has a constant mass.
Perfect plane of symmetry about the x, y and z axes.
Very little/negligible inertia coupling between wing and body of MFWF.

## Ports

### Inputs
 #### `F_aero(N)` - Aerodynamic Forces [N]
 #### `M_aero(Nm)`- Aerodynamic Moments [Nm]

### Outputs
 #### `abx aby abz` - acceleration of flyer
 ####  `Vbx Vby Vbz` - velocity of flyer
 ####  `Euler_rates` - Euler Rates
 ####  `p q r`  - Body angular rates
 ####  `Euler Angles` - Euler angles (phi theta psi)
 ####  `Xb' Yb' Zb'` - Position of flyer in inertial frame
 ####  `Vx' Vy' Vz'` - Velocity of flyer in inertial frame
 ####  `ang_accl` -Angular acceleration

## Constants
####  `massmomentOfInertia` - I
####  `mfwfMass(kg)`        - m

## Theory
The single rigid body dynamic model is utilized [2].

## Future Work
The following assumptions should be modified in the rigid body model:
1. Perfect plane of symmetry should only be applied to the x and z axis, the inertia tensor matrix (I) should include the y-axis.
2. The inertia tensor matrix (I) can also be determined directly using MSC Adams simulation.
3. The rotation matrix defining the Euler angles should be modified in adherence with the 3-2-1 Euler convention.  

## References
[1] David B.Doman, Michael W.Oppenheimer, David O.Sigthorsson: Dynamics and Control of a Minimally Actuated Biomimetic Vehicle: Part II-Control. AIAA 2009-6160, AIAA Guidance, Navigation, and Control Conference, 10-13 August 2009.

[2] J.V Caetano: Rigid-body Kinematics Versus Flapping Kinematics of a Flapping Wing Micro Air Vehicle. Published by Control and Simulation Department, Aerospace Faculty, Delft Netherlands, 2015. 

