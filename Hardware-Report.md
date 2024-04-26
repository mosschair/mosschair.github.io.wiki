![](https://imgur.com/a/om0Jjah)# Motors
MOSS Chair- Motor Controlling

![](https://imgur.com/a/om0Jjah)


For our motor controlling system we used Copley Controls Accelnet Micro Panel DC powered servo drive for position, velocity, and torque control of AC brushless and DC brush motors. These compact programmable motor drives come with software which helps developers test and tune their motor’s performance, making it an ideal choice for future development.  With a rating of 18 A for peak current and 10A continuous, these servo drives are to support the 250W 24V Brushed DC motors to its current limits. The software and datasheet can be downloaded from under the Accelnet Software and Datasheets:
 https://copleycontrols.com/support/























The Motor drive supports a wide variety of command sources for each operating mode. As this system is currently operating in Velocity mode we chose to use a PWM signal corresponding to the scaled max speed, Currently set to rpm corresponding to 30 RPM (Actual RPM is scaled down by 4 of input due to feedback setup) This can be adjusted in the velocity loop of the tuning file using the CME2 software, accessible in the github.














 Also note that the current limit is set to 6 Amps as we did not want motors producing higher torques until structural integrity is strengthened. This can be changed in the current loop of tuning file:




For integration with ROS framework, it is likely that future developers will opt for the positional control operating modes, which can be commanded using a variety of sources as well, though it is recommended to use CAN communication for smooth integration with ROS networking. This can be changed in the settings of the tuning file.
















The encoder feedback, mounted to the wheel’s inner shaft, sends single ended quadrature feedback. As the servo Drive only accepts differential quadrature, there is a converter attached accordingly.  The encoder signals are able to be sent through pins 10,11,25, and 26 of the drive as seen on page 12 of the data sheet. This may be essential for future navigation and path planning: 

Note that in future system designs it is recommended to have encoders attached to the motor itself and not the load, as it would not only be more precise but also easier to implement in a modular framework. 
