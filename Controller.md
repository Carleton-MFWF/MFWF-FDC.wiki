# Controller

## Description
Take in the control command from reference block and the current state from the rigid body model. Output will go the plant block. Also this is the part we need to import to Arduino.
Made up of the [outer loop](Outer-Loop) and [inner loop](Inner-Loop).

### Input
#### `C_in.control` - Control  input Bus
Command signals from reference
#### `C_in.sensor` - Sensor input Bus
Measurements from sensor model

### Output
#### `Cout`- Output Bus
Control output will be sent to plant block, and also to the visualization block.

## Theory
The controller needs to translate the command signal to something that the plant can read. For example, height command will become flapping frequency. 

## Future Work
If the plant requires more variables, then additional control systems are needed. 


