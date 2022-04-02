# Time Dependent Model

## Description
The time dependent aerodynamic model simulates the flapping wings of the MFWF to generate the aerodynamic forces and moments. These forces and moments are calculated at every timestep of the simulation, throughout each wing stroke. This allows the non-linear time-varying dynamics of flapping wing flight to be represented in the simulation environment.

## Assumptions
In order to model the aerodynamic behaviour of the MFWF's wings, a number of simplifying assumptions are made. The list of assumptions below represents the qualitative assumptions made that led to mathematical simplifications in the model.
* The wings are rigid
* The wings are rectangular (Note that this assumption is corrected by the Force Correction Factor)
* Angle of attack is constant along the wing, only changing its sign at the upstroke/downstroke transition
* The velocity of the air over the wing (the free-stream velocity) is equal and opposite to the velocity of the wing
* The wing stroke follows a sinusoidal pattern

## Ports

### Inputs

#### `flappingFrequency` - Motor flapping frequency [rad/s]

#### `chordLength` - Length of the wing chord [m]

#### `sparLength` - Length of the wing spar [m]

### Outputs

#### `aerodynamicForces` - 3x1 force vector [N]

#### `aerodynamicMoments` - 3x1 moment vector [N]

## Theory
The primary framework used to develop this model is a version of blade element theory as implemented by Sigthorsson, Oppenheimer and Doman [1]. Their work was adapted to accommodate the differences in flapping and control between their subject flyer and our MFWF. In essence, the lift and drag forces are found for infinitesimal sections of the wing surface and then integrated over the wing to find the total forces. These forces are then used in conjunction with the MFWF dimensions to find the moments.

## Future Work

## References
