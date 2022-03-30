# DC Motor

## Description
Approximation of DC motor with electronic speed controller (ESC) that takes a target flapping frequency as a command outputs the actual flapping frequency generated from motor. 

## Limitations
* Currently all constant values are approximate placeholders and do not reflect motor selected for MFWF. 

## Ports

### Input
#### `flapping_freq_tgt (rad/s)` - Flapping frequency target
Controller targeted flapping frequency in rad/s.


### Output
#### `flapping_freq_tgt (rad/s)` - Flapping frequency
Actual flapping frequency response from DC motor in rad/s.

## Constants
### `ESC_P`
Electronic speed controller proportional gain.
### `ESC_I`
Electronic speed controller integral gain.
### `R`
Electric resistance in Ohms.
### `L`
Electric inductance in H.
### `Kt`
Motor torque constant in Nm/A.
### `Ke`
Electromotive force constant in V/rad/s.
### `J`
Moment of inertia of the rotor in kgm^2.
### `b`
Motor viscous friction constant (damping) Nms.

## Theory
[Discussion of any theory used in model]

## Future Work
* Proper tuning from hardware test data.
* Addition of modelling of gears with gear ratio to convert motor output to flapping frequency to match with MFWF flapping mechanism.

## References
[DC Motor Speed: Simulink Modeling](https://ctms.engin.umich.edu/CTMS/index.php?example=MotorSpeed&section=SimulinkModeling)
