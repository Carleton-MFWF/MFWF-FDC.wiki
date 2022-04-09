# Wing Moments

## Description

## Limitations and Assumptions
The primary assumption of this model is that the centre of pressure of the wing is located at its geometric centre.

## Ports

### Inputs

#### `forceComponents` - The 3x1 force vectors from the left and right wings [N]

#### `strokeParameters` - The stroke parameters used to calculate the location of the centre of pressure [Various]

### Outputs

#### `aerodynamicMoments` - The 3x1 vector of moments acting on the centre of gravity of the MFWF [Nm]

## Constants

#### `r_CGtoWR_L` - The distance from the centre of gravity to the wing root of the left wing [m]

#### `r_CGtoWR_R` - The distance from the centre of gravity to the wing root of the right wing [m]

## Theory
Described in [1], the fundamental equation used to develop the moments in the body frame is as follows.

\begin{equation}
    M^{B} = r^{CP} \times F^{WR}
\end{equation}

Where 

\begin{equation}
    r^{CP} = r_{CG}^{WR} + r_{WR}^{CP}
\end{equation}

See the Maple script calculating the centre of pressure for more information.

## Future Work 
The primary work required to improve the moment generation is to update the location of the centre of pressure of the wing. Currently, the assumption is that the centre of pressure is located at the middle of the wing. This assumption is incorrect and was made to expedite implementation. The true centre of pressure of the wing should be found and implemented into the model.

## References
[1] Sigthorsson, Oppenheimer, Doman; (2012). Flapping wing micro air vehicle aerodynamic modeling including flapping and rigid body velocity. 50th AIAA Aerospace Sciences Meeting Including the New Horizons Forum and Aerospace Exposition
    



