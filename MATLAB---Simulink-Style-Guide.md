# MATLAB Simulink Style Guide
## Naming Conventions
### Files
- use `snake_case` for file and function names

### Variables 
- any constants should be accompanied by the units and name of constant
    - Example: `g = 9.81; % [m/s^2] gravitational acceleration`
  
## Simulink Models
Any constants required for the model should be saved either in the model workspace or a linked data dictionary.

Models should be accompanied by a wiki page of the same name that includes a brief description of the model, a description of the input and output signals, revision history, assumptions, and additional notes. See [Model Page Template](Model-Page-Template).
