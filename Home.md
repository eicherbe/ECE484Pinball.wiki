# ECE 484 Project - Pinball Machine

Members: Ben Eicher, Bradley Gartner, Carl Porter, Jerry Chen

## Proposal for Building a Pinball Machine:

### Introduction:
We propose to design and construct a pinball machine that uses a combination of custom and premade components. Our pinball machine will feature a variety of interactive components, including a goalie, lights, bumpers, flippers, ball retrieval system, split tunnel, spinning wheel, scorekeeper, and sound effects/music. Each feature will be implemented using a combination of hardware components, sensors, and a microcontroller.

### Features and Implementation:
#### Goalie (IR Remote + Servo):
Features
The goalie mechanism will be controlled by an IR remote for two-player game experience and a servo. The servo will move the goalie left and right to block the ball's path, adding an extra challenge to the gameplay.

Implementation
The servo is powered by the arduino and the player mode will be controlled by the IR mode. Based on the input the arduino receives, it will set the servo to swivel on its own (1-player mode) or be controlled by the IR remote (2-player mode). Four buttons will be reserved for this function on the IR remote. Two buttons for the player mode options and two buttons for the direction of the servo. Each time one of the direction buttons is pressed, the servo will be incremented in that direction. When it reaches its limit, pressing the button in the same direction will have no effect.

#### Lights (IR Remote):
Features
The pinball machine will include programmable LED lights, which can be controlled with an IR remote. These lights will enhance the visual appeal of the machine and provide feedback to the player during gameplay.

Implementation
The lights will be controlled with an IR remote that will change based on the input of the user. They will remain constant during gameplay.

#### Bumpers (Solenoids + Vibration Sensor):
Features
Bumpers will be implemented using solenoids and a vibration sensor. When the ball hits a bumper, the solenoids will activate, causing the bumper to move and create movement detected by the vibration sensor for scorekeeping.

Implementation
The vibration sensor will be attached to the solenoid via a 3D printed holder. When the solenoid is activated by the bumper, the vibration sensor contacts will close, and send a high digital signal to the arduino, and count the milliseconds (or number of times the sensor reports high) and translate that into a score.

#### Split Tunnel (IR Sensors and 3D Printed):
Features
The split tunnel feature will be constructed using 3D printed parts. It will consist of one path splitting into multiple paths that the ball can travel through. It will use IR sensors to detect which path it goes to and determines how many points it will give. 

Implementation
The split tunnel will be 3D printed and attached to the left side of the machine. The angle of entry of the ball will determine the path it takes. The top of the tunnel will be removable in case the ball gets stuck.

#### Spinning Wheel (Servo + 3D Printed):
Features
A spinning wheel will be implemented using a continuous servo and 3D printed components. The spinning wheel will add randomness to the game since it can move the ball in any direction.

Implementation
The spinning wheel will be controlled by a continuous servo motor. The speed and direction of the spinning wheel will remain constant during gameplay.

#### Score Keeper (LCD):
Features
An LCD screen will serve as the scorekeeper, displaying the player's current score and other information throughout the game.

Implementation
The LCD will be updated based on the response of the sensors found throughout the board. The screen will have the current score displayed as well as the high score.

#### Sound Effects & Music (Audio):
Features
The pinball machine will feature a built-in audio system to provide sound effects and music during gameplay. Sound effects will activate depending on which sensors are activated during the game.

Implementation
The DFPlayer has a microSD card reader that can read files from the card. Audio will be transferred to the card using a computer. The DFPlayer also supports the SPI protocol which will be used to communicate with the arduino that controls the pinball machine. The DFPlayer also has built in volume control, track change, and other commands that can be implemented in the pinball machine via the arduino. The DFPlayer will be connected to a small speaker that will play music and sound effects.

### Schematic:
![Schematic Image](https://github.com/eicherbe/ECE484Pinball/blob/main/Pinball_Design_MK1.jpg)

### Process
#### Goalie
#### Spinning Wheel
#### Bumper
For the bumper, we decided to go with copper tape around both the bumper itself and the playfield. Adding the copper tape to the playfield allows us to create a simple circuit, with the metal marble acting as a switch. When the metal marble connects the playfield and the bumper, voltage is sent from the playfield to the bumper, which then fires the solenoid to launch the marble.

### Results