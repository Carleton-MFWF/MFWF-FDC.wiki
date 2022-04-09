# [Outer Loop]

## Description
[A square root controller, a constant frequency line ,and the position error in X and Y.  ]

## Limitations
[During debug, extra scopes are necessary to be add in. and the feedback is from rigid body which does not contain noise that generated in the sensors.]
## Ports

### Input of system
#### [control.z] - [name]
[command height of z, from reference]
#### [sensor.z] - [name]
[current height of z, from rigid body model]
#### [sensor.Vz] - [name]
[current velocity of z, from rigid body model]

### Input by user
#### [0.4] - [P]
[Proportional gain of the square root controller]
#### [0.01] - [acceleration max]
[Maximum acceleration allowed in additional to 9.81]
#### [P0.7,I0.5,D0.1] - [PID controller]
[Another Input can be tuned]
#### [2*pi] - [Hz to Rad/s]
[unit exchange]
#### [44] - [constant Freq(Hz)]
[the constant frequency you want to check the performance  of the motor model. If in use connect it to z_cmd directly]

### Output
#### [z_cmd] - port name
[Will forward into the inner loop]
#### [port label] - port name
[port description]

## Constants
### [constant name]
[constant decription]

## Theory
[Discussion of any theory used in model]

## Future Work
[Any future work that needs to done]

## References
[List of references]
