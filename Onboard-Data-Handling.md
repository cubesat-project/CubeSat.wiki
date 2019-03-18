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
An onboard computer that is compatible with both spirit and opportunity has been chosen, based on parts chosen by other teams. This includes EPS and Comms, and other peripherals for the camera and ADCS team. The prototype will be built using the Nucleo-F429ZI which has a similar processor as the Endurosat OBC. The prototype will consist of 3 Nucleo boards. One will act as the "camera" which will send an image to the "OBC" module, which will package the data into packets to be loaded over a CAN bus to the "communications" module which will reassemble the data.

Chosen hardware: [Endurosat OBC](https://www.endurosat.com/products/cubesat-onboard-computer-obc/)

Current prototyping (capstone) hardware: [NUCLEO-F429ZI](https://os.mbed.com/platforms/ST-Nucleo-F429ZI/)

[Set up development environment on MacOS](https://medium.com/@zlt1213/develop-stm32f4-discovery-board-on-mac-os-part-1-dca644816e5)

[Set up development environment on Windows](https://www.riuson.com/blog/post/setup-eclipse-stm32cubemx-on-windows-v2)

# Current Challenges
* Getting familiar with the prototype hardware's SDK