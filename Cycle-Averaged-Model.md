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

Coefficient Lift and Drag [1]:
![CLCD](img/coefficent_lift_drag.png)

### Cycle Averaging Force
![CAF](img/cycle_avg_force.png)

![CAF1](img/force_vs_AoA.png)
###  Cycle Averaging Moment
![CAM](img/cycle_avg_moment.png)

## Theory
This year work is relative on the Oppenheimer's article. All the function can find from the Oppenheimer's article. The code already posted in github.

## Future Work

We should have our own coefficient lift and drag in the future.​

The formula also needs to be improved according to the project.

## 
[1]<div class="csl-entry">Oppenheimer, M. W., Doman, D. B., &#38; Sigthorsson, D. O. (2010). Dynamics and control of a biomimetic vehicle using biased wingbeat forcing functions: Part I - Aerodynamic model. <i>48th AIAA Aerospace Sciences Meeting Including the New Horizons Forum and Aerospace Exposition</i>, <i>January</i>. https://doi.org/10.2514/6.2010-1023</div>
