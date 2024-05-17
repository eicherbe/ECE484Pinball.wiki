# ECE 484 Project - Pinball Machine

Members: Ben Eicher, Bradley Gartner, Carl Porter, Jerry Chen

## Proposal for Building a Pinball Machine:

## Introduction:
We proposed to design and construct a Mario themed pinball machine that uses a combination of custom and premade components. Our pinball machine will feature a variety of interactive components, including a goalie, launcher, bumper, flippers, split tunnel, spinning wheel, scorekeeper, and music. Each feature will be implemented using a combination of hardware components, sensors, a laptop or Raspberry Pi, and microcontrollers.

## Features and Implementation:

### Goalie (Laptop + Arduino + Servo):
#### Features
The goalie mechanism will be controlled by a laptop or Raspberry Pi an Arduino, and a servo for a two-player game experience. The servo will move the goalie left and right to block the ball's path, adding an extra challenge to the gameplay.

#### Implementation
The servo is controlled by the laptop or Raspberry Pi and Arduino. The Laptop in this example runs a python script that uses machine learning to perform facial detection. Once the second player's face is identified, it converts the camera's coordinates of the player's face into servo positions. The data is then sent through serial communication to the Arduino, which then controls the servo's movement. In return, the servo swivels to mimic the movements of the second player on the camera. You will need an extra power supply for the goalie. This can be done using a 4 AA battery case and a mini breadboard. You will need to wire the VCC and ground pins of the servo to the mini breadboard along with the VCC and ground of the power supply. You then will take another ground wire and connect it with one of the ground pins on the Arduino. The signal wire can be on any PWM pin on the Arduino.
![Servo](https://github.com/eicherbe/ECE484Pinball/assets/158392727/299ebc2a-1d26-44e0-930e-e894e6254fa3)

### Goals (IR Sensors and 3D Printed):
#### Features
Three circular goals are located in the back of the play field. The two goals located in the left and right corners of the board are each worth 500 points, while the goal in the middle of the board is worth 1000 points.

#### Implementation
Three holes were drilled into the board of the playfield. These size of these holes were cut to ensure the ball could fall through the machine and return to the player. To keep consistency with the theme of the pinball machines, we opted to stylize the corner goals as Warp Pipes from the Super Mario Bros. games. A ramp was designed and printed to allow the ball to reach the top of the pipe before dropping down into the board. To track the score of the game, IR sensors were mounted under the playfield and would detect when a ball passed through the board. Based on which hole through which the ball fell, a set number of points would be awarded to the player. The score distribution is 500 points for the corner goals, and 1000 points for the middle goal.

### Flippers (IR Remote + L298N Motor Driver + Car Actuators):
#### Features
The flipper mechanism is controlled by an IR remote to add a unique way for operating them. This implementation also gives a possible option for people with disabilities to use pinball machines. 

#### Implementation
The IR remote sends a unique signal to the receiver for the Arduino to control. The top left button activates the left flipper and the top right button activates the right flipper. You must wait for the flipper to retract before you can send a signal again so timing is key to succeed. The schematic below shows how to connect an actuator to the L298N and to the Arduino (Excluding the second one and the IR receiver). The second actuator can be wired similar to the first (using in3, in4, and enB on the L298N) and the IR receiver can be connected to any digital pin.
![actuator](https://github.com/eicherbe/ECE484Pinball/assets/158392727/2b978ac6-ec98-42c6-b2e7-288e08212bb6)

### Bumper (Solenoid + Vibration Sensor):
#### Features
A bumper will be implemented using solenoids and a vibration sensor. When the ball hits a bumper, the solenoids will activate, causing the bumper to move and create movement detected by the vibration sensor for scorekeeping.

#### Implementation
For the bumper, we decided to go with copper tape around both the bumper itself and the playfield. Adding the copper tape to the playfield allows us to create a simple circuit, with the metal marble acting as a switch. When the metal marble connects the playfield and the bumper, voltage is sent from the playfield to the bumper, which then fires the solenoid to launch the marble. When the solenoid is fired, a vibration sensor that is attached to the solenoid will detect the vibration of the solenoid being fired and record points.

**Figure: Cross Section of Bumper Model**

![Bumper cross section](https://github.com/eicherbe/ECE484Pinball/blob/main/bumper%20print.png)

### Launcher (Solenoid):
#### Features
The launcher is the first user action in the game. The user must place the ball into play by hitting the button, which will launch the ball into the playing field.

#### Implementation
The launcher is implemented by having a solenoid controlled by a button. When the button on the side of the pinball machine is pressed, the solenoid will fire, which will launch the ball into the play area. In order to direct the ball into the play field, we 3D printed a wedge and wall to direct the ball where we wanted it to go.

### Split Tunnel (IR Sensors and 3D Printed):
#### Features
The split tunnel feature was constructed using three separate 3D printed parts. It consists of two paths through which the ball can travel. IR sensors are used to determine which path the ball took and how many points the player has earned.

#### Implementation
The split tunnel was 3D printed across three separate pieces and attached to the left side of the machine to form a two path tunnel. The top of the tunnel was left open for convenient access. A specially designed mount for the IR sensors was printed to hold them above the tunnels. The two IR sensors are wired into an Arduino and will add to the total score when trigged by the ball passing underneath. If the ball travels closest to the wall, 10 points will be awarded to the player. If the ball travels on the path closest to the center of the play field, the player will be awarded 50 points. The following image shows an IR sensor connected to pin 2 in an Arduino.

<img width="400" alt="IR_Sensor_Schematic" src="https://github.com/eicherbe/ECE484Pinball/assets/144960754/b3013685-b782-4096-a339-e9e4c4784a3d">

### Spinning Wheel (Servo + 3D Printed):
#### Features
The spinning wheel on the right side of the playfield was implemented using a continuous servo and 3D printed components.

#### Implementation
The physical spinning wheel is a 3D printed piece with a Power Star on top to keep consistent with the Mario Bros. theme. The spinning wheel is controlled by a continuous servo motor mounted underneath the playfield. The speed of the spinning wheel remains constant during gameplay. However, the direction and duration of rotation will be changed throughout the game by the Arduino. An array was initialized containing 10 different durations. These durations are chosen at random and the direction is changed on every other selection. For instance, the wheel could spin clockwise for 3 seconds, then counterclockwise for 4 seconds, and then clockwise again for 2 seconds. The image below shows a continuous servo motor wired into pin 9 in the Arduino.

<img width="400" alt="Continuous_Servo_Schematic" src="https://github.com/eicherbe/ECE484Pinball/assets/144960754/36666f93-66ef-407d-8e3e-c7d0eb1d5445">

### Score Keeper (I2C LCD):
#### Features
A 4x20 LCD screen was used as the time and score keeper. The player has 120 seconds to score as many points as possible.

#### Implementation
There are two parts to the LCD display; time and scoring. The timer is displayed on the top of the screen and updates each second, counting down from 120. The bottom half is dedicated to the scoring of the game. Whenever one of the five IR sensors scattered around the board triggers, the respective score will be added to the total and the LCD screen will update. An I2C LCD was used and the wiring diagram can be seen below.

<img width="400" alt="LCD_Schematic" src="https://github.com/eicherbe/ECE484Pinball/assets/144960754/bae4dbbc-34d6-40a3-8e34-a60c8ede13ee">

### Music (Audio):
#### Features
The pinball machine features a built-in audio system to provide music during gameplay. Music will play in a set order, from start to finish of tracks.

#### Implementation
The DFPlayer has a microSD card reader that can read files from the card. Audio will be transferred to the card using a computer. The DFPlayer also supports the SPI protocol which will be used to communicate with the arduino that controls the pinball machine. The DFPlayer also has built in volume control, track change, and other commands that can be implemented in the pinball machine via the arduino. The DFPlayer will be connected to a small speaker that will play music from various Mario Kart tracks and Space Cadet from Windows 3D Pinball.

### Assembly:
Using information from the sections above, connect all the sensors together based on your desired layout. You can use hot glue or other methods to connect all the 3D printed components and sensors. Files for Arduino Uno and L298N mounts were provided to connect to the pinball machine. Refer to the schematic section and photos to see where everything is placed.

### Schematic:
<img src="https://github.com/eicherbe/ECE484Pinball/blob/main/ECE_484_Final_Schematic.png" alt="Schematic Image" width="750">


### Cost Of Project

* Solenoids (x3): $30.00
* Spring Kit (x1): $8.99
* Car Door Lock Actuators (x2): $8.99
* IR Sensors (x5): $10.00
* Continuous Servo (x2): $10.00
* Speaker (x1): $3.00
* Arduino Uno (x4): $108.00
* 9 Volt Battery (x4): $10.00
* Copper Tape [Bought from Blake and Chris] (x1): $1.00
* LCD (x1): $13.00
* 3D Filament Spool (x1): $15.00
* Wire (1/2 spool 12 gauge) (x1): $7.50
* TOTAL: $225.48

### Time Spent

For this project, our group spent quite a lot of time working on proposing, drafting ideas, and building the machine. With our multiple meetings to draft ideas, 3D print parts needed, and build the machine, we believe that we spent approximately 40 hours of work.

### Final Design:

Front:
![front](https://github.com/eicherbe/ECE484Pinball/assets/158392727/f0bcfc37-6f0f-44ed-b8a9-68a068c0b579)

Left:
![Left](https://github.com/eicherbe/ECE484Pinball/assets/158392727/9914f21f-2944-4e3b-81ba-9cab97b92670)

Right:
![right](https://github.com/eicherbe/ECE484Pinball/assets/158392727/059c40ab-c2ea-4b48-a64d-041d40068572)

Back:
![back](https://github.com/eicherbe/ECE484Pinball/assets/158392727/ace9c805-a728-41f0-9e03-5fa2059e9993)

## Video Demonstration

[Link To Demo](https://www.youtube.com/watch?v=Ql-Cu-7Gxs4)



