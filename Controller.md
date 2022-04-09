# [controller]

## Description
[Take in the control command from reference block and the current state from the rigid body model. Output will go the plant block. Also this is the part we need to import to Arduino]

### Input
#### [C_in.control] - [Input Bus]
[Command signals from reference]
#### [C_in.sensor] - [Input Bus]
[current from rigid body model]

### Output
#### [Cout] - [Output Bus]
[Control output will be sent to plant block, and also to the visualization block]

## Theory
[The controller needs to translate the command signal to something that the plant can read. For example, height command will become flapping frequency.  ]

## Future Work
[If the plant requires more variables, then new control system is needed. ]


