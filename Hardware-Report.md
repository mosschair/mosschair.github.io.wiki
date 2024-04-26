# Motors

For our motor controlling system, we used Copley Controls Accelnet Micro Panel DC powered servo drive for position, velocity, and torque control of AC brushless and DC brush motors. These compact programmable motor drives come with software that helps developers test and tune their motor’s performance, making it an ideal choice for future development.  With a rating of 18 A for peak current and 10A continuous, these servo drives are to support the 250W 24V Brushed DC motors to their current limits. The software and datasheet can be downloaded from under the Accelnet Software and Datasheets:
 https://copleycontrols.com/support/
--> Software --> CME2 Software Ver 8.0 and --> Datasheets --> Accelnet Micro Panel CANopen ACJ Datasheet

The Motor drive supports a wide variety of command sources for each operating mode. As this system is currently operating in Velocity mode we chose to use a PWM signal corresponding to the scaled max speed, Currently set to rpm corresponding to 30 RPM (Actual RPM is scaled down by 4 of input due to feedback setup) This can be adjusted in the velocity loop of the tuning file using the CME2 software, accessible in the GitHub.

Also, note that the current limit is set to 6 Amps as we did not want motors producing higher torques until structural integrity is strengthened. This can be changed in the current loop of the tuning file.

For integration with the ROS framework, future developers will likely opt for the positional control operating modes, which can be commanded using a variety of sources as well, though it is recommended to use CAN communication for smooth integration with ROS networking. This can be changed in the settings of the tuning file.

The encoder feedback, mounted to the wheel’s inner shaft, sends single-ended quadrature feedback. As the servo Drive only accepts differential quadrature, there is a converter attached accordingly.  The encoder signals are able to be sent through pins 10,11,25, and 26 of the drive as seen on page 12 of the data sheet. This may be essential for future navigation and path planning: 

Note that in future system designs it is recommended to have encoders attached to the motor itself and not the load, as it would not only be more precise but also easier to implement in a modular framework. 

Note: we were not able to attach photos to this Wiki. Please check this [link](https://docs.google.com/document/d/1QzFqxRy9sQWBPlEi_qhS6NUqirSEK9wnMASdOany1nE/edit) for supporting photos.

# Robotic Arm

Below I have the STL files for each of the 3D printed components for the arm:

1.      armtopcover1.stl
2.      armtopcover2.stl
3.      armtopcover3.stl
4.      Auriculaire3.stl
5.      Bolt_entretoise7.stl
6.      CableHolderWristV5.stl
7.      coverfinger1.stl
8.      elbowshaftgearV1.stl
9.      GearHolderV1.stl
10.   gearpotentioV1.stl
11.   HighArmSideV3 (1).stl
12.   HighArmSideV3.stl
13.   Index3.stl
14.   LowArmSideV3 (1).stl
15.   LowArmSideV3.stl
16.   Majeure3.stl
17.   PistonanticlockV2.stl
18.   PistonbaseantiV2.stl
19.   PivPotentioSquareV3 (1).stl
20.   PivPotentioSquareV3.stl
21.   ReinforcerV2 (1).stl
22.   ReinforcerV2.stl
23.   ringfinger3.stl
24.   robcap3V2.stl
25.   robpart2V4.stl
26.   robpart3V4.stl
27.   robpart4V4.stl
28.   robpart5V4.stl
29.   RotaWrist1V4.stl
30.   RotaWrist2V3.stl
31.   RotaWrist3V3.stl
32.   RotcenterV3.stl
33.   RotGearV6.stl
34.   RotMitV3.stl
35.   RotTitV4.stl
36.   RotWormV5.stl
37.   servobaseV1.stl
38.   servoholderV1.stl
39.   spacerV1.stl
40.   thumb5.stl
41.   topsurface6.stl
42.   topsurfaceUP6.stl
43.   WristGearsV5.stl
44.   WristlargeV4.stl

Additionally, I used several motors to operate the fingers and wrist, these are high torque, low rpm, with a very limited range of motion, about 180 degrees.
	MG946R: These were used for the fingers
https://www.amazon.com/Mallofusa-MG946R-Digital-Torque-Helicopter/dp/B06Y2B4RRY
	MG996R: This was used for the wrist
https://www.amazon.com/MG996R-MG996-Metal-Digital-Torque/dp/B093FWR28R
	You could use either or for either the fingers or the wrist. Amazon generally has the same parts as a distributor but cheaper. The arm is designed to fit motors of this exact size, so if you plan on using different ones, or changing the size of the arm, make sure the parts still fit. These motors are also very power hungry, and to run all 5 at once takes about 7V, which the motors will use up fast, so have a lot of batteries, or get a rechargeable power supply, or regulator.

