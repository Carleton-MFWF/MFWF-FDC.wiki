# Plant

## Description 
The plant serves to model the Micro-Flapping-Wing-Flyer and all components relevant to its flight and control. This includes the wings and body of the flyer as well as the motor and servos.

## Limitations
The subsystems in the plant are subject to numerous simplifying assumptions that are discussed in their respective sections. 

## Ports

### Input

#### `motor_input.flapping_freq` - Commanded flapping frequency [Hz]
Flapping frequency commanded by the controller

#### `motor_input.pitch` - Commanded pitch [deg]
MFWF pitch commanded by the controller

#### `motor_input.yaw` - Commanded yaw [deg]
MFWF yaw commanded by the controller

#### `motor_input.roll` - Commanded roll [deg]
MFWF roll commanded by the controller