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

## **Stage 1 - Preliminary Design**
### **Background**
#### **History of CubeSat**
CubeSat began in 1999 as a collaborative effort between California Polytechnic State University and Stanford University. The goal was to promote skills and interest in space initiatives by developing the framework of small-scale satellite deployment and missions. Through partnerships with NASA, CSA, and other space agencies, universities were given access to space at an affordable cost. NASA generously offered to cover the transportation and deployment costs for the satellites in exchange for valuable data and mission reports. The smaller scale and development costs make CubeSat Projects ideal for conducting multiple high risk and single-purpose missions. CubeSat Projects are also ideal learning experiences for students who plan on progressing their career in the space-systems engineering field[8].

#### **What is a CubeSat?**
CubeSats are small spacecraft’s designed to specifications established by Cal Poly and Stanford. Like the name suggests, CubeSats are satellites comprised of cube units referred to as 1U’s (one unit). Each 1U CubeSat is 10 cm x 10cm x 10cm with a mass of approximately 1 to 1.33kg (see Figure 1). This design specification reduces the cost by standardizing components to a size that is cheaper to transport and deploy. Established standards also help ensure that all satellites will be compatible with NASA’s third-party payload dispensers. CubeSats can be composed of multiple 1Us presenting a variety of possibilities in terms of structural design (see Figure 2). The naming convention of CubeSats are also based on the number of 1Us in the structure [9].

![alt text](https://github.com/cubesat-project/CubeSat/blob/master/STRU%20--%20Opportunity/Stage%201%20-%20Specification%20Design/What%20is%20a%20CubeSat%201.jpg "How heavy is a satellite?")

![alt text](https://github.com/cubesat-project/CubeSat/blob/master/STRU%20--%20Opportunity/Stage%201%20-%20Specification%20Design/What%20is%20a%20CubeSat%202.jpg "Dimensions")

#### **CubeSat Deployer**
When the CubeSats are ready for transport into space, they are loaded into dispensers and fastened to the launch vehicle. Dispensers hold the CubeSats during travel and eject them into space on command. CubeSat dispensers come in various designs to accommodate for different CubeSat sizes. Each dispenser also has specified constraints which the CubeSat must adhere to. The designated dispenser for deploying
Figure 1- Size of a 1U CubeSat
Page 15 of 148
the CCP CubeSat is the NRCSD. NanoRacks has launched 14 CubeSats as of July 13th, 2018, with 9 of them being sent into Low-Earth Orbit (LEO) [7].

![alt text](https://github.com/cubesat-project/CubeSat/blob/master/STRU%20--%20Opportunity/Stage%201%20-%20Specification%20Design/Deployer%202.jpg "Nanoracks Deployer")

#### **Review of Previous CubeSat Projects**
##### Ex-Alta 1
The CSA collaborated and funded a CubeSat project with students at the University of Alberta, making it their first ever CubeSat, illustrated in Figure 0-4. The Ex-Alta 1 CubeSat was successfully deployed on May 26th, 2017 with the mission to collect information on space weather. Refer to Appendix A-3 for mission details. This marked one of the first Canadian University student teams to launch a CubeSat into space [10]. The University of Alberta was able to provide students with hands on experience and the ability to send their own designs into space primarily through the CSA’s contributions, similar to the recent opportunity given to Western University students [11].

![alt text](https://github.com/cubesat-project/CubeSat/blob/master/STRU%20--%20Opportunity/Stage%201%20-%20Specification%20Design/ExAlta.PNG "Ex-Alta 1")

##### SwissCube
In September, 2009, SwissCube became the first successful satellite ever launched by Switzerland, illustrated in Figure 0-5 [12]. Designed by École Polytechnique Fédérale de Lausanne in collaboration with the European Space Agency, the Swisscube’s primary objective was to photograph a phenomenon known as “nightglow”, which exists 100 km above Earth’s surface [13]. Refer to Appendix A-3 for mission details. With an initial expected lifespan of 1 year, the Swisscube has now been added to a program called “CleanSpace One”, launched by the Swiss Space Center. This project is tasked with collecting space debris, most notably the SwissCube, which is still in orbit and active in 2018 (now commanded by amateur radio enthusiasts) [12].

![alt text](https://github.com/cubesat-project/CubeSat/blob/master/STRU%20--%20Opportunity/Stage%201%20-%20Specification%20Design/SwissCube.PNG "SwissCube")

#### **Mission Failures**
A study of the first 100 CubeSat’s deployed showed that the majority of CubeSat failures have been through university-led missions [15]. Mission failures can result from power supply, communications, software, radiation control, or mechanical interface design flaws. As shown in Figure 0-6 below, failures from a mechanical cause account for 8% of all CubeSat failures from 2000 to 2012. It can also be inferred that many of the electrical breakdowns or system failures result from radiation related causes. Commercial off-the-shelf electronics and inadequate thermal design contribute to missions not meeting their potential lifespan.

![alt text](https://github.com/cubesat-project/CubeSat/blob/master/STRU%20--%20Opportunity/Stage%201%20-%20Specification%20Design/stats.PNG "Mission Failures")

Most of these errors can be attributed to a lack of system-level functional tests performed on the CubeSat once fully constructed. The issue of time constraints makes it difficult for students to allocate enough time for adequate testing. Michael Swartwout states that “more time needs to be devoted to system-level functional testing rather than mechanical, thermal, and radiation issues.” [15]

### **Project Objective and Scope**
#### **Project Objective**
The primary objective of the Structural and Thermal (Opportunity) team is to design and develop the exterior structure of the CubeSat and to build the structure strong enough so that it can withstand the intense and random vibrations that it will endure during launch. The secondary objective is to utilize thermal regulating techniques to ensure the satellite survives the harsh environmental conditions of space once it has been deployed from the International Space Station.

#### **Project Scope**
Launching a 2U CubeSat equipped with two AR/VR cameras into orbit entails many jobs and responsibilities, however the structural and thermal team will only focus on constructing the structure as well as selecting the necessary feasible methods for thermal regulation. This is to ensure the satellite can survive the thermal limits of space while also maintaining an appropriate internal temperature for the components inside to be able to operate as requested. Stated by the CSA, the temperature range of space is found to be -20˚C to +50˚C so this will be the base temperature range used for analysis [3] by the team. The structure must also be able to withstand the random vibrations during launch and the tumbling which will occur following deployment from the NRCSD. NanoRacks has stated that this range of vibrational frequencies is found to be between 20 Hz and 2000 Hz [7].

Finite Element Analysis will be initially used by the structural and thermal team on a CAD model of the chosen design to ensure the environmental conditions are being met before proceeding to building a full scale prototype. With the full scale prototype the team will carry out vibration tests on a shaker table to test various vibrational frequencies as well as perform a thermal test. There are many common techniques to do thermal testing for a satellite such as a bake-out test, thermal cycle test, or thermal vacuum cycling test [16]. The bake-out test is the more feasible method of thermal testing for the team considering the technology available for use at Western’s facilities. The Experimental Mineralogy Laboratory in the Earth Sciences building offers high-temperature furnaces [17].

The internal components and features such as communications, power and power distribution, attitude control, and software are outside of the scope for the structural and thermal team and will be completed by other sub-teams. The ground operations and onboard data handling are also not in scope for the this project, however the mass and thermal budgets must be enforced to those sub-teams by the structural and thermal team to ensure the CubeSat does not exceed the mass budget of 3.6 kg as set by NanoRacks [7].

The project will be determined to be a success if the structure is able to withstand the random vibrations experienced during launch to ensure the internal components within will not be damaged as well as be able to survive the harsh and varying temperature ranges of space once the CubeSat has been deployed.

### **Customer Requirements**
The CubeSat is to be designed, built, and prepared for the CSA as they will be making the arrangements for the launch and covering any related logistics costs. The CubeSat is also being designed for NanoRacks as it is to be launched from the NRCSD. The CSA is the primary customer to the CubeSat project and NanoRacks is the secondary customer, since all communication with them will be through the CSA.

The most important requirement mentioned by the CSA and NanoRacks, is that the CubeSat is to be deployed in a safe manner which will not affect the ISS and their mission. Ensuring a smooth and successful launch from the NRCSD is of the utmost importance to the CSA and NanoRacks. They have advised that “some CubeSat projects failed the final progress/safety review when the satellite structure could not fit smoothly into the NRCSD. The importance of the mechanical subsystems cannot be overlooked.” [3]. NanoRacks emphasizes that the mechanical interface requirements are to be strictly adhered to for an optimally safe design. They expect the CubeSat to be constructed and assembled so that all critical dimensions are within the suitable tolerances determined by the NRCSD interface requirements.

The CSA has outlined specific launch environment characteristics that the CubeSat must endure once deployed from the ISS. All components must withstand these elements and be designed to operate after the anticipated worst-case scenarios. The satellite is to be designed to be operated in space and to survive the duration of the mission. The CubeSat structure and all of the integrated components must be environmentally friendly and safe within LEO. The CSA also prohibits any frangible materials to be used and the CubeSat itself is not to have any deployables.

The flight safety and integration requirements that govern the NRCSD have been provided by means of the NanoRack’s Interface Definition Document (IDD). This document “provides the minimum requirement set to verify compatibility of a small satellite with the NanoRacks CubeSat Deployer system” [7]. This document provides all of the detailed, relevant information required to launch the CubeSat from the NRCSD. The structural and mechanical system categories provide the relevant information in regards to the manufacturing of the CubeSat assembly, installation into the NRCSD, vibrational conditions, thermal environments, and material selection (bill of materials). Further analysis of the requirements outlined in the IDD are stated below in the Design Specifications and Targets section.

The design of the CubeSat will be verified against these requirements to assure complete satisfaction by the CSA and NanoRacks.

### **Design Specifications and Targets**
The design specifications for CubeSat satellites are based primarily upon the constraints set forward by the CSA and NanoRacks, as these are the parties responsible for putting the device into Low Earth-Orbit (LEO). Further specifications will be based upon the request from Canadensys for on-board cameras.

Targets to be met will be based upon the constraints given, as they are a requirement that must be met. There is no freedom pertaining to these constraints. The Structural and Thermal subsystem freedom is primarily in the structure design and choice of thermal control.

#### **Nanoracks and CSA Requirements**
The following subsections will provide summaries of the specific constraints developed by the CSA and NanoRacks. These constraints are firm, however they can be adjusted if necessary by submitting a Request for Deviation to the CSA and NanoRacks for consideration [7]. All requirements are outlined in the NRSCD Interface Definition Document (IDD) and the CCP Design Specification [3].

It is important to note that the CSA indicates in the CCP that the IDD is the primary source for requirements, and in the event of a contradiction between the CCP and IDD documents, the IDD is given priority. All requirements outlined in the following subsections are taken from the IDD, unless indicated otherwise. Refer to Appendix A-1 for the CCP Design Specification, as it is not readily available online.

#### **Safety Requirements**
This subsection presents requirements regarding the protection of crew, as well as the atmosphere and LEO.

* The CubeSat shall not have any sharp corners or edges on the chassis or any accessible area.
* Stress Corrosion resistant materials from Table 1 of MSFC-SPEC_522 are preferred
* Materials must comply with:
* JSC 27472 Rev. B
* JSC 63838 Rev. B
* JSC 66869
* Applicable NASA guidelines for hazardous materials and selecting non-metallic materials
* Shall not use any non-metallic materials with a Total Mass Loss greater than 1%
* Shall not use any non-metallic materials with a Collected Volatile Condensable Material greater than 0.1%
* The CubeSat shall have secondary locking features on all fasteners for components that would not be held captive by the structure should they come loose.

#### **Mechanical Requirements**
This subsection outlines many of the physical attributes that CubeSat designs must meet. For the Structural and Thermal Subsystems, it presents requirements for external dimensions and rails, mass and center of mass, and mechanical interfacing with both the NRCSD and the other CubeSats inside the NRCSD. The following list provides some details of these requirements (relating only to Structural and Thermal Subsystems):

* The CubeSat will be launched from a NRCSD, and must have an XYZ coordinate system that matches that of the NRCSD.
* The positive Z-face of the CubeSat will enter the NRCSD first [3]
Page 21 of 148
* The CubeSat will have continuous rails in each of its four corners running along the Z-axis. These will be the only interface with the NRCSD, as illustrated in Figure 0-7 at the end of this subsection. The rails will be designed as follows:
* The rails will have a width of 6mm
* Rounded edges with a radius of 0.5mm ± 0.1mm
* 2U length of 227mm.
* The rails will extend in the Z direction a minimum of 2mm beyond the ± Z faces of the CubeSat
* The rail ends will be coplanar with a tolerance of ±0.1mm.
* The rails will have a hardness equal to or greater than Hard Anodized Aluminum (Rockwell C 65-70). See Figure 1 for an example of the rails.
* The rails will have a roughness equal to or less than 0.6 micron
* The XY face of the CubeSat will have dimensions as illustrated in Figure 0-8 at the end of this subsection.
* The CubeSat will have a mass less than the 2U mass requirement of 3.6 kilograms
* The CubeSat will have a center of mass that is within the following range relative to its geometric center: ±2mm in the X- and Y-direction, ±4mm in the Z-direction.
* The CubeSat shall withstand a deployment velocity of 0.5 to 2 m/s upon ejection from the NRCSD, and a tipoff rate of up to 5 deg./sec/axis.
* The CubeSat shall withstand a 1200N force across all rail ends in the Z-axis
* The CubeSat shall have deployment switches embedded in the -Z faces of the rails

![alt text](https://github.com/cubesat-project/CubeSat/blob/master/STRU%20--%20Opportunity/Stage%201%20-%20Specification%20Design/NRCSD1.PNG "Nanoracks Dimensions 1")

![alt text](https://github.com/cubesat-project/CubeSat/blob/master/STRU%20--%20Opportunity/Stage%201%20-%20Specification%20Design/NRCSD2.PNG "Nanoracks Dimensions 2")

#### **Launch Environments**
This subsection outlines requirements pertaining to the forces and atmospheric burdens that the CubeSat must withstand. These requirements will impact all components of the CubeSat, however as stated previously, the focus of this report is on the Structural and Thermal subsystems:

* The CubeSat shall withstand quasi-static acceleration of ±4 time’s gravity along the Y and Z axis, and ±7 time’s gravity along the X axis.
* The CubeSat shall meet vibration testing requirements in both the soft-stow and hard-mount configurations. Refer to section 4.3.2 of the IDD for complete details.
* The CubeSat shall have a Maximum Effective Vent Ratio of no more than 5080cm. See Equation 1 at the end of this subsection.
* The CubeSat shall be capable of withstanding a relative humidity of 25% to 75%.
* The CubeSat shall be capable of withstanding a temperature range from -20 to 50 degree Celsius [2]. This value is taken from the CCP, as it is more conservative.
* The CubeSat shall withstand an airlock pressure of 104.8 kpa and a depressurization rate of 1 kpa/sec.

![alt text](https://github.com/cubesat-project/CubeSat/blob/master/STRU%20--%20Opportunity/Stage%201%20-%20Specification%20Design/Formula%201.PNG "Maximum Effective Vent Ratio")

#### **Operational Requirements**
* The CubeSat shall have a minimum lifetime of 3 months

#### **Ground Processing Requirements**
* The CubeSat shall be developed in a clean environment of minimum Class 100,000 rating

#### **Space Debris Mitigation Requirements**
* The CubeSat shall not have detachable parts during operation
* CubeSat failure shall not create detachable parts

#### **Canadensys Aerospace Corporate Requirements**
Canadensys Aerospace Corporation (Canadensys) has presented a requirement that the CubeSat carry two 190 degree AR/VR capable cameras onboard. The cameras will be provided by Canadensys and will face in opposite directions and create 2 hemispheres of visual data, which can be stitched together to create a complete 360 degree video experience without capturing the CubeSat in the center. This aspect of the design is one of the unique features of this CubeSat, as it will be the first ever of its kind. Past CubeSat missions have featured onboard cameras, but they only provided photographs along a single axis, meaning the photo can only be taken based on the attitude of the CubeSat and its orbit, greatly limiting their use.

The cameras in this design, along with all other necessary controls, must communicate via a UHF or S-Band antenna. In order to utilize the UHF Antenna and to fit in the NRCSD, the cameras must be mounted on opposing X-Y-faces. This poses new requirements for the design, as they will limit the available surface area needed for solar panels.

At the moment, no details of the camera specifications are available except for the mass, volume and preliminary general dimensions. The design aspects and requirements are based upon discussions with Dr. Cross in meetings and via social media. Due to a lack of official documentation, this aspect of the design is subject to change, and will be formally updated in future reports. The following is a summary of the preliminary requirements:

Incorporate two cameras to create a complete 360 degree video or photograph from two 190 degree fields of view, with the following physical characteristics (per camera):

* Volume: 50x50x50mm
* Mass: 150g
* Power: >0.5W idle, 3W processing
* Maximize the quality of the images and the viewing area (countersunk or exposed)
* Utilize a UHF omni-directional antenna for communication with the ground station.
* Images must be of high enough quality to be used for learning purposes at the Nunavut Arctic College.
* Cameras to be provided by Canadensys

### **Conclusion**
After an in-depth literature review of the requirements and constraints, as well as successful and unsuccessful past launches, a general direction for further project phases and milestones has been developed. From reviewing past launches, the trends indicate that almost all designs chose either a post and panel modular structure design, or a Monobloc style structure design with panels, with most groups using some form of aluminum alloy. This review also indicated that it is standard practice to employ passive thermal controls, due to space and power constraints.

The next steps in the design process will include concept generation, evaluation and selection. This will require a review of available materials and their feasibility, evaluation of fasteners including epoxy and mechanical fasteners, and also an evaluation of the machining techniques available in the student machine shop, UMS and off-campus service providers. Concept generation will also require research into available thermal regulation techniques, including possible proprietary techniques being developed at Western.

## **Stage 2 - Conceptual Design**

### Introduction
The state of the art literature review performed previously for interim report 1 resulted in a large list of potential structural and thermal control features to be considered for the CubeSat Opportunity. The features must all interface with each other, requiring a thorough evaluation and selection process, which will be presented in this report.

As outlined in interim report 1, Opportunity is a 2U CubeSat. As per the NanoRacks IDD, a 2U CubeSat has maximum outer dimensions of 10 cm x 10 cm x 22.7 cm, and maximum mass of 3.6 kg [18]. All CubeSats must also interface with the NRCSD strictly with rails, no other contact can be made including communications. The unique payload of this CubeSat is a pair of cameras that will create an immersive 360 degree VR/AR viewing experience.

The design of a CubeSat is an iterative process due to the strict specifications and testing requirements. Along with these requirements, the CubeSat must be designed well enough that it can survive the extreme environment of both rocket launch and space. These environments present many challenges to designers. The CubeSat must endure high vibration and acceleration loads applied by the rocket during takeoff. These forces can cause parts to come loose, causing issues such as communication failure or power failure. Designing a structure to withstand these loads involves analyzing the forces themselves and the direction of their application, and using geometric designs to distribute loads evenly. Designers must avoid stress concentration or flaws that can cause stress fractures, especially where fasteners are used. Once in space, new challenges emerge, primarily in the form of thermal control. With temperatures plummeting as low as -150 degrees Celsius when the satellite enters the eclipse, and then rising as high as 100 degrees Celsius in direct sunlight, maintaining an operational temperature can be difficult, but there are many tools to choose from.

There are hundreds of possible combinations of thermal controls, and these present many more challenges. Designers must have a strong understanding of the thermal control interfaces and functionality to ensure the CubeSat does not leave the survival temperature range of any parts onboard. Both active and passive features must be considered, as well as the inherent thermal energy in the CubeSat from the onboard equipment.

The following report will provide a detailed technical analysis of the various thermal and structural design options available, as well as an examination of the complete concept generation, evaluation and selection process for the CubeSat Opportunity. A final conceptual design must be chosen, and all structural and thermal aspects evaluated for feasibility before moving into the detailed design phase of the project. This will be accomplished using a go/no-go screening, decision matrix and Failure Mode Effects Analysis.

### Background

#### **Statistics**
* CubeSat mission is considered successful if it is able to operate for 90 days or longer
* 875 Cubesats successfully deployed
* missions led by academia have an average success rate of 45% due to lack of system-level functional testing

#### **Interaction Diagram**

![alt text](https://github.com/cubesat-project/CubeSat/blob/master/STRU%20--%20Opportunity/STRU%20-%20Opportunity%20Interaction%20Diagram.PNG "Logo Title Text 1")

#### **Quality Functional Deployment (QFD)**
##### (refer to Appendix B-1)

The Quality Functional Deployment (QFD) technique was used to identify the relationship between Engineering Specifications and Customer Requirements. A ranking system from 1-9 was used to measure the relevance of engineering specifications when compared to each other, and weightings of importance were established. The specifications of competing CubeSats (SwissCube and Exalta) were also ranked and used to help determine some of the final design target values. While this is an excellent tool for identifying design targets, the nature of the CubeSat project has rendered it somewhat redundant because said target values were already set by NASA and the CSA. Target values marked as “Variable” in the QFD will be determined in the detailed design phase once sufficient information has been received from the other subsystem groups.

Target Values:
* Mass: ≤ 3.60 kg
* Volume: ≤ 2.27e-3 m3
* Rotational Speed: 0.83 RPM / Axis
* Cost: < $30,000

#### **Functional Decomposition and Morphological Analysis**
##### (refer to Appendix B-2)
The Function Decomposition Technique was used to break down complex objectives into simpler, essential functions. In this case, two flow charts were made to address the structural and thermal aspects of the design. Once the essential functions have been determined, the Morphological Analysis technique was used to further decompose said functions into specific solutions.

In terms of structural design, the essential function was structural integrity. This was further broken down into specific assembly properties and structural configurations. In terms of thermal design, the essential function was thermal regulation. This was also broken down into potential thermal devices and methods. The result was a variety of potential design implementations and features.

The results of the Functional Decomposition and Morphological Analysis provided a wide array of devices and methods to be analyzed for use in the design of Opportunity. The analysis of these devices is covered in Section 2.3 – Section 2.5. The individual structures and thermal devices are examined, as well as some of the scientific theory involved in the thermal devices.

#### **Structure**
##### Monoblock
The monoblock structure design is very simple in nature, and very effective. It is manufactured by machining the structure design from a single block of material. This type of structure was used in the design of the SwissCube, utilizing electrical discharge machining (EDM) [18]. This type of machining allows the designer to finish with squared corners, instead of round corners that result from more common manufacturing methods, such as a lathe or mill [19]. Once complete, holes can be tapped for fastening as needed, and panels attached to enclose the internal features or mount solar panels.
Due to the monoblock’s manufacturing method, it can also take advantage of space between and outside the rails, something that is difficult to do with the post and panel assembly. As seen in Figure 9 below, this space allows the monoblock to increase its XY dimensions from 10cm x 10cm to 11.9cm x 11.9cm. This adds a large amount of internal volume that is typically missed in modular CubeSat designs.

##### Post and Panel
Post and panel (P&P) assembly is the most commonly used structural design for CubeSats due to its simplicity for construction and adaptability for various mounting configurations. The idea of P&P is to have the external loads carried by the posts (rails) to try and maximize the available internal volume inside the CubeSat. This is beneficial, considering a common problem with CubeSats is the limited volume for necessary payload and required components. There are many different post and panel designs that each offer different locations of pre-drilled holes for mounting solar panels and internal components. The designs can be optimized to reduce excess material, which also influences the base mass for the CubeSat.
Some P&P structures are available off the shelf from suppliers such as CubeSatShop and Innovative Solutions in Space (ISIS). Many P&P assemblies come pre-built, and some are designed to fit universally into a range of dispensers such as P-POD, ISIPOD, and NRSCD, while others are designed to fit into a single deployer [20].

#### Heat Transfer
The Law of conservation of energy states that energy cannot be created or destroyed. Energy can however be transferred by a system interfacing with its surroundings in the form of heat and work. There are three means of heat transfer: conduction, convection, and radiation [21].
##### Conduction
The most common mode of heat transfer is conduction. Conduction is the transfer of heat via a transfer of energy between particles or groups of particles through a solid or stationary fluid at the atomic level. Fourier’s law of thermal conduction is used to find the heat flux [21]:

[heat flux image goes here]

The negative sign is placed to show that the heat transfer always travels in the direction of decreasing temperature gradient. In orbit, the CubeSat will specifically face transient conduction since the temperature difference that drives the process is always changing. The orbit of the Earth around the Sun follows an elliptical path and therefore the radiation absorbed by the CubeSat will vary between a maximum and minimum value depending on its distance from the Sun. This absorbed radiation will heat up the CubeSat and in turn initiate the temperature gradient required for conduction to take place.

##### Convection
Convection is the transfer of energy (in addition to conduction) between a fluid in motion and generally a pipe, duct, or along a surface. The transfer of heat is highly dependent on the nature of the flow. There are two types of convection: natural convection and forced convection. Natural convection involves the motion in a fluid due to gravity and a density gradient whereas forced convection takes place when the motion in the fluid is caused by a fan or pump. The simplified convection equation is presented in Equation 3 [20]:

[convection eqn goes here]

The CubeSat will not have to face any type of external convection due to the fact that space is a vacuum and has no medium for convection to take place. With the CubeSat also having a vent (as required by NanoRacks) to depressurize the interior in order to create a vacuum within the structure, the only internal convection would be introduced by heat pipes, which are discussed in Section 2.5.2.

##### Radiation
The third mode of heat transfer – radiation, is the transfer of thermal energy by electromagnetic waves. Radiation, unlike conduction and convection, does not require a material medium and in fact is most efficient when a vacuum is the medium. The net transfer of energy by radiation between two surfaces can be found using the simplified Equation 4:

[radiation picture goes here]

There are three sources of radiation that the CubeSat will experience, making radiation the most dominant mode of heat transfer when compared to convection and conduction. Those sources of radiation are direct sunlight, sunlight reflected by the Earth (Albedo), and IR energy emitted from the Earth.

The thermal radiation energy that falls on a surface is subject to one of three actions; absorption, reflection, and transmission [22]. They can each be represented as a fraction of the total radiation fallen on the surface and their resulting sum must equal to one. Therefore it is expressed as shown in Equation 5:

[radiation picture 2 goes here]

The CubeSat itself may also radiate thermal energy as a method of cooling. In order to take advantage of this, it is important to analyze the emissivity of different materials, and compare it to the purpose of the surface the material will represent. A material with a high emissivity (an ideal radiator has an emissivity of 1 and is called a black body), is very efficient at emitting thermal energy. Emissivity can be calculated using the Stefan - Boltzmann equation, as follows in Equation 6 [23]:

[stefan-boltzmann equation goes here]

J=Energy radiated per unit area of a black body per unit time [Jm-2s-1]
=Stefan-Boltzmann Constant [5.67x10-8 Js-1m-2K-4]
T=Absolute temperature [K]

The total energy absorbed by the surface can be determined using the cosine law, as follows in Equation 7:

[cosine law eqn goes here]

Qa = power absorbed [W]
So = Solar Constant [1367 Wm-2]
 = Absorptivity
 = Angle of incidence

#### Thermal Devices
##### Thermistors
A thermistor, or Thermally Sensitive Resistor (their original name) are semiconductors in which the resistance of the material changes with temperature. They have many uses, however their primary application is as a temperature sensor. There are two types of thermistor, Negative Temperature Coefficient (NTC) and Positive Temperature Coefficient (PTC). NTC thermistors are used as temperature sensors and as such will be employed on the CubeSat Opportunity. Thermistors can be made of various materials, each with different benefits and drawbacks. An example of a copper wire thermistor is presented below, in Fig. 10. They also have coatings such as glass or epoxy, which are used as a shield from humidity, corrosion and physical damage [25]. The resistance of the thermistor is what determines the effective temperature range that it can sense, typically +/- 50 degree Celsius [26]. For this reason, it can be beneficial to have various thermistor types for the temperate ranges experienced in space.

[thermistor image goes here]

Other temperature measuring devices include resistance temperature detectors (RTD’s) and integrated circuits, however these are more expensive and less sensitive and stable. Due to the effectiveness of thermistors, their consistent use on other CubeSat’s, and their low cost, no other temperature measuring devices will be evaluated in detail.

##### Heat Pipes
The function of a heat pipe is a passive liquid-vapor cycle influenced by a capillary pressure force. The construction of a heat pipe consists of a casing, a wick structure, and contains a saturated liquid and its vapor. When heat is applied to one end of a heat pipe that end becomes the evaporator and the other end in turn becomes the condenser. The saturated liquid vaporizes at the evaporator and leads to a decrease in pressure for the remaining liquid and an increase in vapor pressure at the evaporator. The increase in pressure causes the vapor to travel towards the condenser where it then drops in temperature and becomes a saturated liquid again. The saturated liquid is then moved from the condenser back towards the evaporator through the wick structure and the cycle is completed [27].
The casing is usually a highly conductive metal such as copper or aluminum. The working fluids most commonly used for heat pipes are water, ammonia, and methanol as these three have the highest heat flux densities. Certain working fluids are more beneficial than others for certain applications. To elaborate, water has a freezing point of 0 Celsius and therefore wouldn’t work for temperatures lower than that. However ammonia can be used for temperatures as low as -70 Celsius [27]. Heat pipes also come in different types such as axial grooved, meshed, and sintered cross-sections, presented in Fig. 11, below. The axial grooved design has been shown to be more reliable and efficient than the other two based on the concept of increased surface area for conduction to take place. Heat pipes are also very functional due to their ability to be shaped and formed to any configuration to fit the available space which is a key benefit for CubeSats.

[heat pipe picture goes here]

##### Thermal Storage Unit
A thermal storage unit is a phase change material enclosed in a casing. The phase change material cycles between solid and liquid phase. When the temperature of the material is increased it begins to melt and absorb heat energy. When the temperature starts to drop the material begins to solidify again and releases energy to the surroundings. This cycle repeats as the temperature increases and decreases. The thermal storage unit can act as a sink or source, and as such it must be connected to any sinks or sources that require a storage unit by a thermal strap (discussed later in this section).

##### Electric Heater
A thermal device that converts electrical energy to heat. A standard electric heater used for CubeSats consists of a foil element (typically copper or another highly conductive element) covered with a thin film of Kapton, as seen below in Fig. 12. Current is run through the element and converted to heat energy that can be transferred to components through thermal straps. Electric heaters are often used in conjunction with temperature sensors to keep battery temperatures in the operating range [28]. They are great for precise temperature control.

[electric heater picture here]

##### Thermal Straps
Thermal straps are a simple, tidy and effective way to connect heat sources to heat sinks, allowing thermal energy to be transferred via conduction in a controlled manner [20]. Today’s thermal straps are often manufactured to be flexible braids or foil, allowing ease of implementation [29]. The most common materials used for thermal straps are copper and aluminum, however some manufacturers offer more uncommon materials such as carbon, graphite fibre and graphene. Examples of thermal straps made of copper, aluminum and graphene foils are presented in Fig. 13, below. Thermal straps have a conductivity range from 225 W/m.K for aluminum, up to 3500 W/m.K for graphene [30]. Due to their passive nature,
they can be any size, which makes them a good thermal control for CubeSats, where space is limited.

_________________________________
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

### References
## Stage 1 References
1. PreJean, Tristan. “NanoRacks CubeSat Deployer (NRCSD) Interface Definition Document (IDD).” NanoRacks Interface Control Documents, 29 May 2018, nanoracks.com/resources/documents/.
2. “CCP-CSA-00011-MIS-SP Rev P- Design Specifications” Canadian CubeSat Project Design Specification, 21 September 2018, asc-csa.gc.ca/eng/satellites/cubesat/default.
3. “Labs and Research Facilities”. (n.d.). Retrieved October 19, 2018, from https://www.uwo.ca/earth/research/research_facilities/index.html
4. Stevenson Soler Chisabas, Roy. “Method for CubeSat Thermal-Vacuum Cycling Test Specification” 47th International Conference on Environmental Systems, 20 July 2018, https://ttu-ir.tdl.org/handle/2346/72925.
5. “Canadian CubeSat Project: Selected CubeSat Teams” Canadian Space Agency, 04 May. 2018, http://www.asc-csa.gc.ca/eng/satellites/cubesat/selected-teams.asp
6. “CubeSat 101: Basic Concepts and Processes for First-Time CubeSat Developers” National Aeronautics and Space Administration, October, 2017.
7. “What is a CubeSat?” Canadian Space Agency, 12 December 2017, http://asc-csa.gc.ca/eng/satellites/cubesat/what-is-a-cubesat.asp
8. “Ex-Alta 1: University of Alberta's first CubeSat”. 06 June, 2017.
http://www.asc-csa.gc.ca/eng/satellites/cubesat/ex-alta-1.asp
9. “Lift Off Alberta: Launching Alberta’s First Cube Satellite” University of Alberta, 03 February 2014, https://albertasat.ca/lift-off-alberta-launching-albertas-first-cube-satellite/
10. “What is SwissCube?” École Polytechnique Fédérale de Lausanne, October 2011. http://swisscube.epfl.ch/index.php
11. “ESA Announces Vega CubeSat Selection” European Space Agency, 07 June 2008, https://web.archive.org/web/20080718231058/http://www.esa.int/esaED/SEM2BPUG3HF_index_0.html
12. “SwissCube Structural Design and Flight System Configuration: Phase B” École Polytechnique Fédérale de Lausanne, October 2007 http://escgesrv1.epfl.ch/09%20-%20Structures%20and%20configuration/S3-B-STRU-1-4-StructureConfiguration.pdf
13. Swartwout, M. “The First One Hundred CubeSats: A Statistical Look.” January 2015, https://www.jossonline.com/Papers9f99.html.
14. “Canadian CubeSat Project: Announcement of Opportunity” Canadian Space Agency, 20 Dec. 2017,www.asc-csa.gc.ca/eng/funding-programs/funding-opportunities/ao/2017-canadian-cubesat-project.asp.
Page 26 of 148
15. “Canadian CubeSat Project: Selected CubeSat Teams” Canadian Space Agency, 04 May. 2018, http://www.asc-csa.gc.ca/eng/satellites/cubesat/selected-teams.asp
16. Kulu, Erik, “Nanosatellite Database”, 11 August 2018, https://www.nanosats.eu/index.html?fbclid=IwAR0ndJo-kmMpvAgetA-HiaAcTJff1xsACHJtup1zVORwRcAIgL7M2MU6EIY#info
17. Venturini, C.C., “Improving Mission Success of CubeSats” Aerospace Report No. TOR-2017-01689, Space and Missile Systems Center, El Segundo, CA.
https://www.nasa.gov/sites/default/files/atoms/files/improving_mission_success_of_cubesats_-_tor-2017-01689.pdf

## Stage 2 References
## Stage 3 References
## Stage 4 References
## Stage 5 References
