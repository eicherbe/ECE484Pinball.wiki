# Playfield and Scoring
## Components
This portion of the project incorporates a spinning wheel, a split tunnel, and an LCD with scoring into the playfield of the pinball machine. All these components are controlled by a single microcontroller. A total of five IR sensors, a 4x20 I2C LCD, a continuous servo motor, and a variety of 3D printed pieces were used to create these features.

### Tunnels and Goals
To add some scoring elements to our pinball machine, a split tunnel and some goals were designed.

The tunnel is comprised of three angled walls to control the direction of the ball. These pieces were 3D printed and then hot glued onto the left side of the playing field. An IR sensor mount was placed above the tunnel to hold the IR sensors. These sensors are responsible for determining when to distribute points to the player. 10 points are awarded if the ball takes the left track of the tunnel and 50 points are awarded if the ball takes the right track of the tunnel.

Three goals were cut into the back of the playfield to allow the ball to drop through the machine before returning to the player. Two goals can be found in top corners of the playfield while a center goal is located behind the Piranha Plant. The two corner goals each have a ramp that will direct the ball into a Warp Pipe to keep consistent with the Super Mario theme. The two corner goals are each worth 500 points and the center goal is worth 1000 points.

### IR Sensors
Five infrared obstacle avoidance sensors were used to control the scoring of the game. Whenever the pinball passes through these sensors, a low signal is sent to the Arduino. Based on which sensor sends the signal, a pre-determined number of points will be awarded to the player. Two of these IR sensors are located above the split tunnel while the remaining three are located underneath the board in front of the goals. The potentiometer on the IR sensors may need to be adjusted to properly detect the pinball and not the playfield surface.

### I2C LCD
A 4x20 LCD screen was used to keep time and score. It was decided to allow for 120 seconds of gameplay. The time is displayed at the top of the screen and updates each second, counting down from 120. The total score is displayed at the bottom of the screen and updates each time the player earns additional points.

### Spinning Wheel
The spinning wheel on the right side of the playfield was implemented using a continuous servo and 3D printed components. The physical spinning wheel is a 3D printed piece with a Power Star on top to keep consistent with the Super Mario theme. The spinning wheel is controlled by a continuous servo motor mounted underneath the playfield. The speed of the spinning wheel remains constant during gameplay. However, the direction and duration of rotation will be changed throughout the game by the Arduino. An array was initialized containing 10 different durations. These durations are chosen at random and the direction is changed on every other selection. For instance, the wheel could spin clockwise for 3 seconds, then counterclockwise for 4 seconds, and then clockwise again for 2 seconds.

## Schematic
The following digram shows the power distribution and pin layout when all components are wired up to one Arduino board. This layout is a representation of the actual layout used in the pinball machine.

<img width="450" alt="Combined_Schematic" src="https://github.com/eicherbe/ECE484Pinball/assets/144960754/f8dac19b-9dce-4016-8315-368e9a267150">

## Code
The following link will take you to the code that made all of these pieces operational. The following code was written through the Arduino IDE.

[484_Playfield.ino](https://github.com/eicherbe/ECE484Pinball/blob/main/484_Playfield.ino)

## Demo
The following link will take you to a live demo. There, you will be able to see the LCD, IR sensors, and spinning wheel in action.

[Pinball Demonstration](https://www.youtube.com/watch?v=Ql-Cu-7Gxs4)