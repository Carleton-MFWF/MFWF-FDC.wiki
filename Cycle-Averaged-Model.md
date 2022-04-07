# Cycle Averaging Force and Moment
## Ports
### input 
**Alpha**: Angle of attack (rad)

**Omega**: 30Hz (test number)

### Constants
**KL and KD**: Equation for coefficient lift and coefficient drag.

**Omega_LW and Omega_RW**: Left and right wing fundamental frequencies.

**Density**: The atmospheric density.

**IA**: The area moment of inertia of the planform about the
wing root.

**CL and CD**: The lift and drag coefficients

**Delta_RW and Delta_LW**: Left and right wing upstroke split-cycle parameters.

**Sigma_RW and Sigma_LW**: Left and right wing downstroke split-cycle parameters.

**DeltaA_RW and DeltaA_LW**: Left and right wing amplitude adjustment terms.

**H_1**: Struve function of order one.

**J_1**: Bessel function of order one.

**eta_RW and eta_LW**: The left and right wing biases.

**w**: The vehicle width.

## Test
### Setting Variables
The wing amplitude adjustment, wing bias, split cycle upstroke and split cycle down stroke will set the input value to zero.

The input alpha number is pi/4 and the omega input is 60*pi.

Coefficient Lift and Drag:
![CLCD](https://user-images.githubusercontent.com/57845696/162309562-936961c8-39be-45f2-815e-a021b68f9d80.png)

### Cycle Averaging Force
![CAF](https://user-images.githubusercontent.com/57845696/162306368-47777242-7fb2-44b8-8383-771be049c584.png)

![CAF1](https://user-images.githubusercontent.com/57845696/162306398-ea5e78ad-38fa-427c-87da-0d3aa1ef30e6.png)
###  Cycle Averaging Moment
![CAM](https://user-images.githubusercontent.com/57845696/162306648-2d435b9a-caf7-47b4-bbfd-f4d8844bfeb7.png)

## Theory
This year work is relative on the Oppenheimer's article. All the function can find from the Oppenheimer's article. The code already posted in github.

## Future Work

We should have our own coefficient lift and drag in the future.​

The formula also needs to be improved according to the project.
