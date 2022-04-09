# Euler Rates

## Description
The Euler rates defines the relative orientation of the rigid body of flyer with respect to a fixed coordinate system. The Euler rates, the body angular rates, Euler angles are simply related to each other using the matrix equation form Ax = b. Within this subsystem contains the rotation matrix that defines the orientation of the flyer, derived by multiply the rotation about the x, y and z axis together. 

## Limitations & Assumptions
Geometrical singularities (angles not uniquely defined) at pitch angle of 90 degree. However, the MFWF is not designed to pitch up to 90 degrees.

## Ports

### Inputs
 #### 1- `w` - {body angular rates, p q r (rad/s)}
 #### 2- `EulerAngles`- {phi theta psi (rad)} 

### Outputs
 #### 2- `EulerRates`- {psi_dot theta_dot phi_dot (rad)} 

## Constants
Not applicable

## Theory
Rigid Body Kinematics {See Analytical Mechanics of Space Systems by Hanspeter Schaub and John L. Junkins} 

## Future Work
1. Special attention should be paid to the naming convention of Euler angles with respect to the x-axis and z-axis used in defining the rotation matrix from the body frame to the inertial frame.
2. Elimination of the geometrical singularity can be achieved by adopting quaternions (derivation can be obtained directly from "rigid_body_dynamics_roughwork" document currently stored in MFWF google drive. Alternatively, see "Analytical Mechanics of Space Systems" by Hanspeter Schaub and John L. Junkins, also uploaded to the MFWF google drive.  
 