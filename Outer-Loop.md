# Outer Loop

## Description
A square root controller, a constant frequency line ,and the position error in X and Y.  

## Limitations
During debug, extra scopes are necessary to be add in. and the feedback is from rigid body which does not contain noise that generated in the sensors.
## Ports

### Input of system
#### [control.z] - [name]
command height of z, from reference
#### [sensor.z] - [name]
current height of z, from rigid body model
#### [sensor.Vz] - [name]
current velocity of z, from rigid body model

### Input by user
#### [0.4] - [P]
Proportional gain of the square root controller
#### [0.01] - [acceleration max]
Maximum acceleration allowed in additional to 9.81
#### [P0.7,I0.5,D0.1] - [PID controller]
Another Input can be tuned
#### [2*pi] - [Hz to Rad/s]
unit exchange
#### [44] - [constant Freq(Hz)]
the constant frequency you want to check the performance  of the motor model. If in use connect it to z_cmd directly

### Output
#### [z_cmd] - port name
Will forward into the inner loop
#### [port label] - port name
[port description]

## Constants
### [9.81]-[weight, gravity feedforward]
The acceleration the flyer need to counter gravity.
### [12.23]
The linear relationship between acceleration and flapping frequency. This constant is got by using he flapping frequency for the flyer to hover (19.1 Hz), and divide it by the hover acceleration (9.81). 
## Theory
[Altitude Control]
<img width="631" alt="image" src="https://user-images.githubusercontent.com/93144388/162552680-a4ebb0a7-976f-4217-9c5e-9d331726d609.png">


## Future Work
[Any future work that needs to done]

## References
[List of references]
