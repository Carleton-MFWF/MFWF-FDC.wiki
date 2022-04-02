# Flapping Parameters

## Description
The flapping parameters subsystem takes the flapping frequency of the motor as an input and continuously generates the stroke angle $\phi$ and the angle of attack $\alpha$ for use in the force and moment calculations. 

## Limitations and Assumptions
As discussed in the documentation for the entire time dependent model, the angle of attack $\alpha$ is assumed to be constant during each stroke and the stroke angle $\phi$ is assumed to follow a sinusoidal pattern.

## Ports

### Inputs

#### `flappingFrequency` - The flapping frequency of the motor [rad/s]

### Outputs

#### `alpha` - The angle of attack of the wings [rad]

#### `phi` - The stroke angle of the wings [rad]

## Constants

#### `strokeAmplitude` - The amplitude of the wing stroke [rad]

#### `wing_alpha` - The absolute value of the angle of attack of the wings [rad]

## Theory
The following equation is used to generate the stroke angle $\phi$ from the flapping frequency of the motor.
\centerline{$\phi = A sin(\omega t)$}
\\\\\\
\begin{equation}
    \phi = Asin(\omega t)
\end{equation}

