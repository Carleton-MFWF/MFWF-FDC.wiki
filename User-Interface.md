# User Interface

## Description
The user interface (UI) allows a user to programmatically interact with the top level of the model and control the configuration used for the simulation.

The UI is a matlab app that can be found inside the UI folder in the project repo. it can be directly run by right clicking and selecting run, or it can be run through the App Designer.
## Limitations
Currently the limitation of the UI is that if a feature was not created with programmatic control, it will need to be updated in order for a new feature to be added to the UI.

## Theory
In order to programmatically control the top level, variant subsystems and the MATLAB workspace are leveraged. Variant subsystems allow for a variable to control which subsystem is active, these blocks allow different configurations to be enabled. The most notable uses of variant subsystems are the sensor system, switching between ideal and real; the command controls each have a variant to enable or disable a command; and the 3D animation is controlled through a variant.

To make a variant subsystem function in the desired way a variable that can be readily accessed and changed by the UI is needed. To achieve this a struct in the MATLAB workspace is used. In the PreLoadFcn callback of the top-level model, the UIuserInputs.m function is called. This function contains code that creates and populates the inputs struct with default values. The UI app can then communicate with the workspace and change values in the inputs struct. Each variable in the inputs struct is used within the model to programmatically control the variants, as well as some constants.

A developer or user can also control the workspace struct directly to change configurations without needing to access the UI.

## Future Work
Create more controllable parameters throughout the model. The base functionality of the UI should be done already, and the only changes wil be reactive and depend on the direction the model goes.

