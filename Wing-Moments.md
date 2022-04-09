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

## Future Work 
The primary 
    



