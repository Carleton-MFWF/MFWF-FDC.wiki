# Inner Loop

## Description
Take the output of the outer loop and transfer them to control output. Then the output will be sent to the motor block in Plant. 
## Input
[Port number 2]-[z_cmd]

[Port number 3]-[xy_cmd]

[control.phi]-[yaw angle command]

[Sensors]
## Output
[control_output.flapping_freq]

[control_output.pitch]

[control_output.roll]

[control_output.yaw]

## Theory
Transfer desired x,y position to desired pitch and roll angles. Then get the angle error between desired angle and current angle, then pass this error message to servo model. Yaw angle was consider as an  input value directly inputted from the operator, and will also be used in the transformation between position and pitch, roll angles.

## Limitations
The roll angle control is not a stable system yet, the solution for now is to add another feedback compensation.

PID gain still needs to be tuned for better response.

## Future work
Transfer the Simulink architecture into C-language and import it into Arduino.  
