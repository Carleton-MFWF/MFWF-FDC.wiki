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
Height error is the difference between the desired altitude and the current altitude of the flyer. The feedback altitude here is not from the sensor, but from the output of the rigid body model. The advantage of this is that the value of the feedback is ideal and will not be disturbed by noise. One task I can think of to be done is to use Lidar sensor to measure the height and generate our own data sheet, then build a sensor model including noise and put it into Simulink, and the selection and construction of suitable filters can also be done later.The sensor model constructed from the manufacturer's data sheet will produce a large error.

The concept of proportional gain inputted into the square root controller is the same as the P gain in PID.

The maximum acceleration set a constraint on the output of the square root controller, which is the expected vertical velocity. In the Figure.\ref{Yi_dc_altw}, A value of 0.01 is being set up for the maximum acceleration. This value means that the maximum additional acceleration on the basis of 9.81 $m/s^2$ can only be 0.01$m/s^2$. This value seems small, but it can provide a relatively stable takeoff and landing, the disadvantage is that the rise time becomes longer. The linear distance is 0.0625m calculated from equation\eqref{eqc_yi_dc22}, it means the square root controller starts to control the flyer from the beginning (height error =1)  until it rise to 0.0625m away from 1m. This is the main feature of the square root controller, when the response is close to the desired height, the velocity slowing down with the acceleration getting smaller as well. Based on the equation \eqref{eq1_yi_dc}, the initial velocity of taking off is about 0.139 $m/s$, and with this initial velocity, the flyer would have rise time about 12 seconds.

## Future Work
[Any future work that needs to done]

## References
[List of references]
