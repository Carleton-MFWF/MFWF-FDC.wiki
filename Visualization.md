# Visualization

## Description
Visualization of MFWF flight such as flyer flight path, controller output, and sensor output.
Includes scope blocks in one consolidated place for viewing. Also includes 3D animation. 

**Note:** 3D animation slows simulation considerably so only keep commented out when not in use).

## Ports

### Input
#### `Control` - Control signals
Set points for the MFWF

#### `Controller_Output` - Controller output
Controller signals to MFWF actuators.

#### `Motor_Output` - Motor output
Motor response from control signals.

#### `6DOF` - Rigid Body Output
Position, velocity, angular rate etc. outputs from rigid body model.

#### `Sensor` - sensor output
Measured position, velocity, angular rate etc. from sensor model.

