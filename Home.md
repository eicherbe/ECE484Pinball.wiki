# ECE 484 Project - Pinball Machine

Members: Ben Eicher, Bradley Gartner, Carl Porter, Jerry Chen

## Proposal for Building a Pinball Machine:

### Introduction:
We propose to design and construct a pinball machine that uses a combination of custom and premade components. Our pinball machine will feature a variety of interactive components, including a goalie, lights, bumpers, flippers, ball retrieval system, split tunnel, spinning wheel, scorekeeper, and sound effects/music. Each feature will be implemented using a combination of hardware components, sensors, and a microcontroller.

### Features and Implementation:
#### Goalie (IR Remote + Servo): The goalie mechanism will be controlled by an IR remote for two-player game experience and a servo. The servo will move the goalie left and right to block the ball's path, adding an extra challenge to the gameplay.

#### Lights (IR Remote): The pinball machine will include programmable LED lights, which can be controlled with an IR remote. These lights will enhance the visual appeal of the machine and provide feedback to the player during gameplay.

#### Bumpers (Solenoids + Vibration Sensor): Bumpers will be implemented using solenoids and a vibration sensor. When the ball hits a bumper, the solenoids will activate, causing the bumper to move and create movement detected by the vibration sensor for scorekeeping.

#### Flippers (Solenoids and Buttons): The flippers will be controlled by solenoids and a button on each side. Players can activate the flippers using the buttons to launch the ball and keep it in play.

#### Ball Retrieval (Solenoid): A solenoid-based ball retrieval system will be integrated into the pinball machine to automatically return the ball to the player after it falls through the bottom of the playfield.

#### Split Tunnel (IR Sensors and 3D Printed): The split tunnel feature will be constructed using 3D printed parts. It will consist of one path splitting into multiple paths that the ball can travel through. It will use IR sensors to detect which path it goes to and determines how many points it will give. 

#### Spinning Wheel (Servo + 3D Printed): A spinning wheel will be implemented using a continuous servo and 3D printed components. The spinning wheel will add randomness to the game since it can move the ball in any direction.

#### Score Keeper (LCD): An LCD screen will serve as the scorekeeper, displaying the player's current score and other information throughout the game.

#### Sound Effects & Music (Audio): The pinball machine will feature a built-in audio system to provide sound effects and music during gameplay. Sound effects will activate depending on which sensors are activated during the game.
