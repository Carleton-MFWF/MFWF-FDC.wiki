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

\begin{equation}
    \phi = A sin(\omega t)
\end{equation}

Where $A$ is the stroke amplitude and $\omega$ is the flapping frequency. Note that in order to avoid discontinuities in the stroke angle of the wings, the inner product $\omega t$ is summed over time in the model implementation.

The following equation is used to generate the angle of attack $\alpha$ from the stroke angle. 

\begin{equation}
    \alpha = - \alpha_w \frac{\dot\phi}{|\dot\phi|}
\end{equation}

Where $\alpha_w$ is the absolute value of the angle of attack of the wings and $\dot\phi$ is the angular velocity of the wings. The result of this equation is that the angle of attack of the wings oscillates between $+\alpha_w$ and $-\alpha_w$ for the downstroke and upstroke respectively.

