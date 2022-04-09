# Time Dependent Model

## Description
The time dependent aerodynamic model simulates the flapping wings of the MFWF to generate the aerodynamic forces and moments. These forces and moments are calculated at every timestep of the simulation, throughout each wing stroke. This allows the non-linear time-varying dynamics of flapping wing flight to be represented in the simulation environment.

## Limitations and Assumptions
In order to model the aerodynamic behaviour of the MFWF's wings, a number of simplifying assumptions are made. The list of assumptions below represent the qualitative assumptions made that led to mathematical simplifications in the model.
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
The architecture of this model leaves room for many improvements that can increase its accuracy. Multiple improvements were identified throughout the first year of the project that are not yet implemented. These improvements generally serve to improve or eliminate the simplifying assumptions made in this model. 
* Addition of wing chord variation along the spar of the wing. By changing the chord length from a constant $c$ to a function $c(r)$ (see wing forces documentation), the true shape of the wing could be used in the simulation. This would eliminate the rectangular wing assumption and remove the need for the force correction factor.
* Addition of angle of attack variation along the wing. This can mean variation along the spar of the wing, the chord of the wing, or both. While likely more challenging to implement than wing chord variation, this would eliminate the rigid wing assumption and allow for more dynamic force generation over the wing surface. Our initial thoughts are that this would likely need to be done in conjunction with the wings and test stand teams in order to retrieve realistic measurements of wing deformation and camber during flapping. These measurements would then be transformed into functions $\alpha(c)$ and $\alpha(r)$ for use in the force calculation (again see wing forces documentation).
* Addition of wing root actuation. Currently the aerodynamic model makes use of empirical correlations from the KU-Beetle to simulate wing root actuation. In order to implement this natively, we suggest splitting the wing stroke into 4 sections: 1st half upstroke, 2nd half upstroke, 1st half downstroke, and 2nd half downstroke in order to cover each stroke quadrant. Within these quadrants, the angle of attack (or average angle of attack) and possibly wing area can be made to independently scale according to the servo positions. In this way the effects of the wing root actuation on the shape of the wing can be modelled. We recommend collaboration with the flapping mechanism team in this regard.
* Improvements to the free-stream velocity. Since the free-stream velocity is modelled as equal and opposite to the wing velocity, the effects of external gusts and perturbations to the air around the flyer cannot be captured in the simulation. We recommend an examination into ways that this can be improved. Our team attempted to include this in the simulation initially, by using the wing velocity as implemented by Sigthorsson, Oppenheimer and Doman [1]. There was difficulty in this implementation and so a simplified approach was chosen.

## References
[1] Sigthorsson, Oppenheimer, Doman; (2012). Flapping wing micro air vehicle aerodynamic modeling including flapping and rigid body velocity. 50th AIAA Aerospace Sciences Meeting Including the New Horizons Forum and Aerospace Exposition