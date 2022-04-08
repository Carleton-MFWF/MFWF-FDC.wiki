# Rigid Body Model

## Description
The rigid body model basically enables a six degree of freedom movement of the flyer in motion. By adapting the single rigid body dynamic model, the equations of motion are implemented in SIMULINK to obtain the the position, velocity and acceleration of the flyer, using the aerodynamic forces and moment as input. 

## Limitations & Assumptions
The currently implemented rigid model is valid for a 2-winged micro flapping wing flyer with a wing-to-body mass ratio less than 5.6%.
The body frame of the flyer is currently modelled geometrically as a "cubical" block element.
The flyer has a constant mass.
Perfect plane of symmetry about the x, y and z axes.
Very little/negligible inertia coupling between wing and body of MFWF.

## Ports

### Inputs
 #### 1- `Aerodynamic Forces` - {F_aero(N)}
 #### 2- `Aerodynamic Moments`- {M_aero(Nm)}

### Outputs
 #### 1- `acceleration of flyer` - {abx aby abz}
####  2- `velocity of flyer`     - {Vbx Vby Vbz}
####  3- `Euler Rates`           - {Euler_rates}
####  4- `Body angular rates`    - {p, q, r}
####  5- `Euler Angles`          - {Euler angles (phi theta psi)}
####  6- `Position of flyer in inertial frame` -{Xbi Ybi Zbi}
####  7- `Velocity of flyer in inertial frame` - {Vxi Vyi Vzi}
####  8- `Angular acceleration` -{ang_accl}

## Constants
####  1- `Mass moment of inertia` - I.
####  2- `Mass of flyer`          - m


## Theory
The single rigid body dynamic model is utilized.

## Future Work
The following assumptions should be modified in the rigid body model:
1. Perfect plane of symmetry should only be applied to the x and z axis, the inertia tensor matrix (I) should include the y-axis.
2. The inertia tensor matrix (I) can also be determined directly using MSC Adams simulation.
3. The rotation matrix defining the Euler angles should be modified in adherence with the 3-2-1 Euler convention.  

