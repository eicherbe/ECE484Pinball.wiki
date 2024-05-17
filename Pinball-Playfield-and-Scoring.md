# Playfield and Scoring
## Components
This portion of the project incorporates a spinning wheel, a split tunnel, and an LCD with scoring into the playfield of the pinball machine. All of these components are controlled by a single microcontroller. A total of five IR sensors, a 4x20 I2C LCD, a continuous servo motor, and a variety of 3D printed pieces were used to create these features.

### Tunnels and Goals
To add some scoring elements to our pinball machine, a split tunnel and some goals were designed. The tunnel is comprised of three walls with some angles to control the direction of the ball. These pieces were 3D printed and then hot glued onto the left side of the playing field. An IR sensor was mounted above the tunnel to hold the IR sensors responsible for determining when to distribute points to the player. 10 points are awarded if the ball takes the left track of the tunnel and 50 points are awarded if the ball takes the right track of the tunnel. Three goals were cut into the back of the playfield to allow the ball to drop through the machine before returning to the player. The two corner goals have a ramp that will direct the ball into a Warp Pipe to keep consistent with the Super Mario theme. The two corner goals are each worth 500 points and the center goal is worth 1000 points.

### IR Sensors
Five infrared obstacle avoidance sensors were used to control the scoring of the game. Whenever the pinball passes through these sensors, a low signal is sent to the Arduino. Based on which sensor sends the signal, a pre-determined number of points will be awarded to the player. Two of these IR sensors are located above the split tunnel while the remaining three are located underneath the board in front of the goals.

### I2C LCD
A 4x20 LCD screen was used to keep time and score. It was decided to allow for 120 seconds of gameplay. The Time is displayed at the top of the screen and updates each second, counting down from 120. The total score is displayed at the bottom of the screen and updates each time the player earns additional points.

### Spinning Wheel
