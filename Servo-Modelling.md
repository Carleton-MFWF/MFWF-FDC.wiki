# Servo Modelling
This is the process performed using servos to determine their response transfer function. 
Process was performed on a larger servo not suited for flight on the MFWF but can be repeated for selected servos.
All related files can be found in the `utilities/servo_modelling` folder.

## Apparatus
- Camera
- Servo motor
- Small coloured object that can be attached to servo arm.
- Arduino microcontroller

## Experiment Procedure

- Program Arduino to move servo in some sort of periodic motion. Example: Square wave
- Place a circular colored object at the end of servo arm. Example: coloured header pin.
- Place camera so that servo is centered in view and that it is has no movement.
- Record video of servo's motion for a few cycles starting with servo in zero position.

## Processing
### Install Requirements
- Have python installed
- Set up virtual environment `python -m venv venv`
- Once environment is activated run `pip install -r requirements.txt`

### Find Range on target object
- Take one of video frames to use as calibration image
- Run `range.py -f HSV -i <imagename.jpg>`
- Adjust values until only your target object is white

### Run servo arm tracking script
- run `track_servo.py -v <path to video file>`
- output should appear in a window drawing the located object and angle arm.
- will output to `output.csv`

### Output File Processing
This step is for processing the output of the servo tracking into a format suitable for estimating the transfer function in MATLAB.

TODO: Automate this task in python script

- Convert theta to proper quadrant and units. 
- Subtract minimum value of the servo to use as your zero point depending on input wave selected.
- Recreate your input wave and line up with servo output.
- Create a csv file with two columns. Example: `data2.csv`
    - `u` - input command
    - `y` - servo response angle
- For the servo test harness you may also create a data file but a column for time needs to be added. See `data3.csv` as an example.

**Note:** See `output.xlsx` for an of processing performed.

### Estimation of Transfer Function
This step will run a MATLAB script that estimates the transfer function from experimental results and update the data dictionary `servo.sldd` which is what `servo_model.slx` references.

- Ensure input file name is correct in the `estimate_tf.m` MATLAB script. 
- Make sure the timestep matches up with your timestep from your data.
- Run the script.
- If results look good, save data dictionary and commit changes.

## References
[Ball tracking with openCV](https://pyimagesearch.com/2015/09/14/ball-tracking-with-opencv/)
