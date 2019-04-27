The **Structures and Thermal (Opportunity) Team** is tasked with designing the preliminary structural design, thermal management system, and manufacturing of a functional prototype for Western University's CubeSat Project. The mission objective is to transmit satellite imagery from Western's CubeSat back to Earth using dual cameras provided by Canadensys. Western Engineering has tasked its senior engineering undergrads with making a CubeSat and fulfilling this mission. A trade-off study is to be conducted from Sept-April 2019 to determine whether S-Band (***Spirit***) or UHF (***Opportunity***) Communications and designs will be used for the CubeSat Project.

The following is a list of UHF-Opportunity's Capstone Goals:
* Design and 3D model the structure to house the CubeSat subsystems from CubeSat system requirements
* Model the configuration of all CubeSat components and mechanical interfaces to ensure all components satisfy the volume requirements
* Perform vibration modeling and analysis to the specifications as provided by the launch provider
* Perform thermal modeling and analysis of the CubeSat and its subsystem components for worst- case hot and worst-case cold conditions
* Perform multiple design and analysis iterations as required through concurrent design principles
* Produce detailed design documentation for the CubeSat structure
* Manufacture the CubeSat structure </font>

***

**Contents**
1. [Current Status](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#current-status)
2. [Statistics](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#Statistics)
3. [Interaction Diagram](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#Interaction-Diagram)
4. [Structural Design](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#Structural-Design)
5. [Thermal Regulation](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#Thermal-Regulation)
6. [Mass Allocation](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#Mass-Allocation)
7. [Other Stuff](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#Other-Stuff)
           <br>7.1 [Camera Specs](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#Camera-Specs)

***

## **Current Status**
* Capstone is complete!
* Doing some final updates to the Wiki

## **Background**
#### **History of CubeSat**
CubeSat began in 1999 as a collaborative effort between California Polytechnic State University and Stanford University. The goal was to promote skills and interest in space initiatives by developing the framework of small-scale satellite deployment and missions. Through partnerships with NASA, CSA, and other space agencies, universities were given access to space at an affordable cost. NASA generously offered to cover the transportation and deployment costs for the satellites in exchange for valuable data and mission reports. The smaller scale and development costs make CubeSat Projects ideal for conducting multiple high risk and single-purpose missions. CubeSat Projects are also ideal learning experiences for students who plan on progressing their career in the space-systems engineering field[8].

#### **What is a CubeSat?**
CubeSats are small spacecraft’s designed to specifications established by Cal Poly and Stanford. Like the name suggests, CubeSats are satellites comprised of cube units referred to as 1U’s (one unit). Each 1U CubeSat is 10 cm x 10cm x 10cm with a mass of approximately 1 to 1.33kg (see Figure 1). This design specification reduces the cost by standardizing components to a size that is cheaper to transport and deploy. Established standards also help ensure that all satellites will be compatible with NASA’s third-party payload dispensers. CubeSats can be composed of multiple 1Us presenting a variety of possibilities in terms of structural design (see Figure 2). The naming convention of CubeSats are also based on the number of 1Us in the structure [9].

![alt text](https://raw.githubusercontent.com/cubesat-project/CubeSat/AdrianPanique-patch-1/STRU%20--%20Opportunity/What%20is%20a%20CubeSat%201.jpg "Logo Title Text 1")

![alt text](https://github.com/cubesat-project/CubeSat/blob/AdrianPanique-patch-1/STRU%20--%20Opportunity/What%20is%20a%20CubeSat%202.jpg "Logo Title Text 1")

#### **CubeSat Deployer**
When the CubeSats are ready for transport into space, they are loaded into dispensers and fastened to the launch vehicle. Dispensers hold the CubeSats during travel and eject them into space on command. CubeSat dispensers come in various designs to accommodate for different CubeSat sizes. Each dispenser also has specified constraints which the CubeSat must adhere to. The designated dispenser for deploying
Figure 1- Size of a 1U CubeSat
Page 15 of 148
the CCP CubeSat is the NRCSD. NanoRacks has launched 14 CubeSats as of July 13th, 2018, with 9 of them being sent into Low-Earth Orbit (LEO) [7].

![alt text](https://github.com/cubesat-project/CubeSat/blob/AdrianPanique-patch-1/STRU%20--%20Opportunity/What%20is%20a%20CubeSat%202.jpg "Logo Title Text 1")

## **Statistics**
* CubeSat mission is considered successful if it is able to operate for 90 days or longer
* 875 Cubesats successfully deployed
* missions led by academia have an average success rate of 45% due to lack of system-level functional testing

## **Interaction Diagram**

![alt text](https://github.com/cubesat-project/CubeSat/blob/master/STRU%20--%20Opportunity/STRU%20-%20Opportunity%20Interaction%20Diagram.PNG "Logo Title Text 1")

## Structural Design

### Structure 
- Other CubeSats have used internal payload for secondary structural elements 

### Vibrations
* Structure must be able to withstand random vibrations (Frequency range of 20-2000 Hz)
* We will only be using sliding or locking connectors to avoid threaded connections possibly becoming loose during launch
*Vibration tests will be done on a shaker table

### Nanoracks
* The CubeSat will be launched from a NRCSD, and must have an XYZ coordinate system that matches that of the NRCSD. The positive Z-face of the CubeSat will enter the NRCSD first.
* The CubeSat will have continuous rails in each of its four corners running along the Z-axis. These will be the only interface with the NRCSD. The rails will be designed as follows:
* The rails will have a width of 6mm
* Rounded edges with a radius of 0.5mm ± 0.1mm
* 2U length of 227mm. 
* The rails will extend in the Z direction a minimum of 2mm beyond the ± Z faces of the CubeSat
* The rail ends will be coplanar with a tolerance of ±0.1mm. 
* The rails will have a hardness equal to or greater than Hard Anodized Aluminum (Rockwell C 65-70). See Figure 1 for an example of the rails.
* The rails will have a roughness equal to or less than 0.6 micron 
* The XY face of the CubeSat will have dimensions as outlined in Figure 2.
* The CubeSat will have a mass less than the 2U mass requirement of 3.6 kilograms
* The CubeSat will have a center of mass that is within the following range relative to its geometric center: ±2mm in the X- and Y-direction, ±4mm in the Z-direction.
* The CubeSat shall withstand a deployment velocity of 0.5 to 2 m/s upon ejection from the NRCSD, and a tipoff rate of up to 5 deg./sec/axis.
* The CubeSat shall withstand a 1200N force across all rail ends in the Z-axis
* The CubeSat shall have deployment switches embedded in the -Z faces of the rails



## Thermal Regulation

We need: ****Operating and Survival temperature ranges of all components panning to be used****

> Temperature Range stated by the CSA is -20˚C to +50˚C 
* Surface Temperatures on the satellite can reach +150˚C and higher in worse case scenarios

* Components must be positioned in a way that heat energy is evenly distributed
* Satellite must roll at a speed that will keep surface exposure even (like a space rotisserie chicken)


**Thermal Regulation Devices:**
<br>Micro-Cryogenic Coolers<br>
Thermal Louvers<br>
Heat exchangers<br>
Deployable radiators<br> 
Heat Pipes<br>
Thermal Straps<br> 
Paint/Thermal Coatings<br>
Heat Storage Unit (composite material, air, wax, water)<br> 
Deployable sunshields<br>
MLI<br>
radiators<br>
Misc. Components with waste heat<br>   

Thermistors/thermocouples will be used for temperature measurement and control



## Mass Allocation

- **Maximum Mass is 3.6 kg** although we are aiming for a 20% margin so about 2.88 kg (6.3 lbs)

- **Mass Budget V1.1** available in Github Code Section

<u>Mass Allocation by Subsystem</u>

| Subsystem     | Current Mass  | Allowable Mass  |
| --- |:-------------:| -----:|
| ACDS      | - - -  | .432kg |
| COMMS-UHF      | - - -      |   .288kg |
| OBDH | - - -      |    .288kg |
| Payload      | .300kg | .432kg |
| EPS-UHF      | - - -      |  .720kg  |
| STRU-UHF | - - -       |    .720kg |

See latest Mass Budget (in code section) or the [Bill of Materials Google Sheet](https://docs.google.com/spreadsheets/d/1WRK4MRE6Tskb0bNPGkQrNDYuIwRfyuizsDTeti0TYX4/edit?usp=sharing) for more information.
***

## Other Stuff

### Camera Specs
* 190 degrees field of view
* Mass = 150g
* Power = <0.5 W; 3W while processing
* Onboard Storage = 2GB + Onboard Processing/Compressing
* USB, RS422 Data Interface
*Camera will also be a unique source of heat

### Miscellaneous Information
* each 1U CubeSat is 10x10x10cm with a mass of approximately 1-1.33kg
* Ex-Alta 1 and SwissCube will be used as example CubeSats for comparisons

### Bibliography


