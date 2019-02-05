# Problem Statement
The cube satellite requires a central control system which can process and relay information
between subsystems for safety and survival of the cube satellite, as well as to achieve the cube
satellite’s research purpose which is to communicate image and location data to the ground
station. The preliminary hardware components chosen by the other subsystems are made by
different manufacturers and use different hardware communication protocols which have
different data rates and interrupts. An appropriate command and data handling (CD&H) board
must be chosen which can handle the different types of serial data. The embedded operating
system must react to interrupts given by the other subsystems by processing serial data and
relaying relevant information to other subsystems.

# Current Status
An onboard computer that is compatible with both spirit and opportunity has been chosen, based on parts chosen by other teams. This includes EPS and Comms, and other peripherals for the camera and ADCS team. Some basic states will be implemented on the prototype which has a similar processor as the Endurosat OBC.

Chosen hardware: [Endurosat OBC](https://www.endurosat.com/products/cubesat-onboard-computer-obc/)

Current prototyping (capstone) hardware: [NUCLEO-F429ZI](https://os.mbed.com/platforms/ST-Nucleo-F429ZI/)

# Current Challenges
* Deciding which tasks/states are useful and important to demonstrate on the capstone prototype
* Deciding how to "simulate" incoming serial data, without implementing a full model
* Getting familiar with the prototype hardware's SDK