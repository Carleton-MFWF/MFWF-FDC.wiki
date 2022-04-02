# Time Dependent Model

## Description
The time dependent aerodynamic model simulates the flapping wings of the MFWF to generate the aerodynamic forces and moments. These forces and moments are calculated at every timestep of the simulation, throughout each wing stroke. This allows the non-linear time-varying dynamics of flapping wing flight to be represented in the simulation environment.

## Assumptions
In order to model the aerodynamic behaviour of the MFWF's wings, a number of simplifying assumptions are made. The list of assumptions below represents the qualitative assumptions made that led to mathematical simplifications in the model.
* The wings are rigid
* The wings are rectangular (Note that this assumption is corrected by the Force Correction Factor)
* Angle of attack is constant along the wing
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

## Future Work

## References
