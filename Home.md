# Lab 7 - Sensors and Feedback Control

# By: Olivia Lohre and Chrissy Witt
# Summary
The goal of this lab is to program a robot to be able to follow a black tape U shaped line on tile floor. With the robot already built, the bulk of this lab consisted of coding in Arduino and using trial and error to find the baseline light sensor values for the program to run. Though as a group we were not able to have to program run without flaws, we gathered an understanding that allowed us to know how to fix the program in the future. The desired outcomes of this lab consisted of following a line, adjusting the direction if either the robot is deviating from its path or the tape curves and stopping and turning around when it reaches the end.

# Materials
- Robot
- Arduino

# Assembly Procedures
1. Initialize constants before setup. This should include all of the TB6612 h-bridge pin connected to the Arduino.
2. Create a loop that will allow the robot to constantly read the line follower voltages and act accordingly using the baseline voltage as a comparison (more about how to find this in the test procedures). The "else if" command is recommended for this step. 
3. The turn and forward commands were found in Lab 6 while testing the mobility and sensing ability of the robot.
4. The commands controlling the robot to adjust its direction to continue to follow the line should focus on changing one wheel to speed up in response to the opposite line sensor detecting the tape, and vice versa.

![code](https://user-images.githubusercontent.com/46691724/54636062-f0909f80-4a5b-11e9-9325-5869c2085533.png)

![lab7](https://user-images.githubusercontent.com/46691734/54636598-300bbb80-4a5d-11e9-9a09-a9eb91914494.png)

# Test Equipment
- Arduino Serial Monitor

# Test Procedures
In order for the program to recognize the difference in the two surfaces (tape and tile), the serial.print command, found above in the code, was used to see the output voltages of the light sensors in Arduino. 
1. Upload the code onto the board and keep the cable connected. For this step, the board and robot need to be on but the wheels do not need to be moving so a separate code with just the serial print for both the light sensors is optional.
2. Open the Serial Monitor located on the upper right-hand side of the Arduino program. In this window, both the right and left sensors should be spitting out numbers simultaneously.
3. Move the right and left sensors over both the tile and the tape and compare the minimum and maximum values for each.
4. Determine the cutoff between each surface. This value will be used in the code in order to tell the robot when to turn, stop and readjust. Note the cutoff voltage could differ between each light sensor which can easily be accommodated in the code.

# Test Results
The results of this experiment depended on whether or not the robot ran two times successfully on the provided tape track.

# Discussion
With quite a few road blocks hit, we were unable to successfully run a full time around the track without difficulties. Though our code appeared that it should run smoothly, each time there was a problem with one of the steps. Even after editing the code countless times, changing our voltage ranges, and ensuring every piece of our equipment was working properly, we were unsuccessful. We stayed for the entirety of the lab and even with the assistance of several others including our TA, our robot could not complete the task.