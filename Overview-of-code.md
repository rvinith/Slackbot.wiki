Code is written in Arduino

MAIN LOOP
* always tracking the user
- Check find object 
- if false immediately stop the robot
- if true 
  - Get distance to object--if it's too close to object slow down
  - Else if too far speed up a little
  - Else if it is within the correct range, keep current speed


MOTOR CONTROL
* Stepper Motor Right and Left functions-- (two separate functions)
- lower level to control motor--to give the correct signals for the motor
* Set Speed
- will use the motor control to set the speed of both motors
- use accelerometer to print car speed after speed has been changed
* Turn car
- will use the set speed to change the speed of each motor and turn the car
- use accelerometer to print speed of each wheel

ACCELEROMETER
* Function to read various values from the accelerometer using this library
https://github.com/adafruit/Adafruit_LSM303

COMPUTER VISION
* Initialize object
- will be used to initialize what the object looks like (like if we are tracking based on color this will pick up and identify the color)
* Find object (boolean)
- simply identifies the object in the camera object prints true
* Get distance to object
- returns distance to object (and print it)



