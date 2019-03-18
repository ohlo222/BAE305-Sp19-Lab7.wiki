# Lab 7 - Sensors and Feedback Control

# By: Olivia Lohre and Chrissy Witt
# Summary
The goal of this lab is to program a robot to be able to follow a black tape U shaped line on tile floor. With the robot already built, the bulk of this lab consisted of coding in Arduino and using trial and error to find the baseline light sensor values for the program to run. Though as a group we were not able to have to program run without flaws, we gathered an understanding that allowed us to know how to fix the program in the future. The desired outcomes of this lab consisted of following a line, adjusting the direction if either the robot is deviating from its path or the tape curves and stopping and turning around when it reaches the end.

# Materials
- Robot
- Arduino

# Assembly Procedures
This lab required a lot of trial and error in running the robot in order to develop the code to complete the task provided.
** code **

# Test Equipment
- Arduino Serial Monitor

# Test Procedures
- In order for the program to recognize the difference in the two surfaces (tape and tile), the serial.print command, found above in the code, was used to see the output voltages of the light sensors in Arduino. 
1. Upload the code onto the board and keep the cable connected. For this step, the board and robot need to be on but the wheels do not need to be moving so a separate code with just the serial print for both the light sensors is optional.
2. Open the Serial Monitor located on the upper right-hand side of the Arduino program. In this window, both the right and left sensors should be spitting out numbers simultaneously.
3. Move the right and left sensors over both the tile and the tape and compare the minimum and maximum values for each.
4. Determine the cutoff between each surface. This value will be used in the code in order to tell the robot when to turn, stop and readjust. Note the cutoff voltage could differ between each light sensor which can easily be accommodated in the code.
- 

# Test Results
Our group ran into troubles toward the end of this lab while trying to run the program on the robot. 

# Discussion
Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?