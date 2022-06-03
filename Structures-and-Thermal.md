## **Contents**
1. [Current Status](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#current-status)
2. [Requirements](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#requirements)
3. [Mechanical Constraints from Nanoracks](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#mechanical-constraints-from-nanoracks)
4. [Things to Consider](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#things-to-consider)
5. [Structural Design](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#structural-design)
6. [Manufacturing](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#manufacturing)
7. [Assembly](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#assembly)
8. [Gold Engraving](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#gold-engraving)
9. [Finite Element Analysis](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#finite-element-analysis)
10. [CAD Drawings](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#finite-element-analysis)

***

## **Current Status**
* Remove unnecessary ADCS components from structural model (photodiodes and GPS)
* Add tuna can at end opposite to antenna 
* Add solar panel model to structural model
* Update axes in Solidworks model to match NRCSD requirements 
***

## **Requirements**

<table class="tg">
  <tr>
    <th class="tg-5j4b">Requirement #</th>
    <th class="tg-5j4b">Requirement </th>
    <th class="tg-5j4b">Parent Req ID</th>
    <th class="tg-5j4b">Verification Strategy</th>
  </tr>
  <tr>
    <td class="tg-0lax">TH-01</td>
    <td class="tg-0lax">The CubeSat's components shall be shielded from extreme temperatures</td>
    <td class="tg-0lax">SY-SS17</td>
    <td class="tg-0lax">   
      <li>Extreme temperatures defined as temperatures which induce component failure</li>
         <li>Success is indicated when components do not reach extreme temperatures in NX thermal simulation results and in thermal chamber testing</li>
</td>
  </tr>
  <tr>
    <td class="tg-0lax">TH-02</td>
    <td class="tg-0lax">The Cubesat shall have temperature sensors</td>
    <td class="tg-0lax">SY-SS17</td>
    <td class="tg-0lax">  
      <li> Inspect physical location of temperature sensors </li>
      <li> Success is indicated by connection of temperature sensors to OBC </li> </td>
  </tr>
  <tr>
    <td class="tg-0lax">TH-03</td>
    <td class="tg-0lax">Subsystem components shall remain within operating temperatures when operating</td>
    <td class="tg-0lax">SY-SS17</td>
    <td class="tg-0lax">  
     <li> Operating temperatures defined by component specs </li>  
     <li> Success is indicated when components remain within operating temperatures while operating in NX thermal simulation results and in thermal chamber testing </li> </td>
  </tr>
  <tr>
    <td class="tg-0lax">TH-04</td>
    <td class="tg-0lax">Subsystem components shall remain within survival temperatures when not operating</td>
    <td class="tg-0lax">SY-SS17</td>
    <td class="tg-0lax">  
     <li> Survival temperatures defined by component specs </li> 
     <li> Success is indicated when components remain within survival temperatures while not operating in NX thermal simulation results and in thermal chamber testing </li> </td>
  </tr>
  <tr>
    <td class="tg-0lax">TH-05</td>
    <td class="tg-0lax">CubeSat temperature levels shall be regulated passively</td>
    <td class="tg-0lax">SY-SS17</td>
    <td class="tg-0lax"><li> No active thermal regulation techniques will be considered </li> 
     <li> Success is indicated by completion of thermal management system integrated into CubeSat with only passive components </li></td>
  </tr>
  <tr>
    <td class="tg-0lax">TH-06</td>
    <td class="tg-0lax">The spacecraft thermal control system must use battery heaters to control internal temperatures according to battery specifications</td>
    <td class="tg-0lax">SY-SS17, MR-PR05</td>
    <td class="tg-0lax"> 
     <li> Success is indicated upon incorporation of battery heaters to manage internal temperatures. </li>
     <li> Success is indicated when battery heaters successfullly manage temperatures in NX thermal simulations and thermal chamber testing</li></td>
  </tr>
  <tr>
    <td class="tg-0lax">TH-07</td>
    <td class="tg-0lax">Heaters used for the purpose of meeting performance specifications must be oversized by a minimum of 25%</td>
    <td class="tg-0lax">SY-SS17, MR-PR05</td>
    <td class="tg-0lax"><li> Performance spec determined through NX simulation and component operating/survival temperatures </li>
     <li> Success indicated by integrating of 25% oversized heaters into CubeSat stack </li></td>
  </tr>
  <tr>
    <td class="tg-0lax">TH-08</td>
    <td class="tg-0lax">Sufficient telemetry and housekeeping information must be provided for monitoring of thermal status</td>
    <td class="tg-0lax">SY-SS09</td>
    <td class="tg-0lax"><li>Connect thermistors, boot up OBC, check for thermal data </li>
     <li> Success is indicated when OBC receives thermal data </li> </td>
  </tr>
  <tr>
    <td class="tg-0lax">TH-09</td>
    <td class="tg-0lax">The CubeSat must be capable of withstanding the temperature extremes outlined in Table 4.5.1.1 (TBC) defined in [AD6] </td>
    <td class="tg-0lax">SY-SS17</td>
    <td class="tg-0lax"><li>Extreme temperatures defined as temperatures which induce component failure </li>
     <li> Success is indicated when components do not reach extreme temperatures in NX thermal simulation results and in thermal chamber testing </li></td>
  </tr>
  <tr>
    <td class="tg-0lax">TH-10</td>
    <td class="tg-0lax">Thermal simulations must be performed using Siemens NX</td>
    <td class="tg-0lax">MR-PR05</td>
    <td class="tg-0lax">
     <li>Success is indicated when NX thermal test results are used to implement thermal management</li>
</td>
  </tr>

  <tr>
    <td class="tg-0lax">TH-11</td>
    <td class="tg-0lax">Removable covers must normally be removed for thermal vacuum testing</td>
    <td class="tg-0lax">SY-SS65, SY-SS66</td>
    <td class="tg-0lax">   
      <li>Removable covers will be inspected to be removable</li>
      <li>Success is indicated when they are removed</li>
</td>
  </tr>
  <tr>
    <td class="tg-0lax">TH-12</td>
    <td class="tg-0lax">TThe Ukpik-1 satellite must pass the Thermal Cycling Tests as per Table 4.5.2.1 (TBC) defined in [AD6]</td>
    <td class="tg-0lax">SY-SS65, SY-SS66</td>
    <td class="tg-0lax">   
      <li>NX simulations will be used to simulate the orbital environment as closely as possible to the thermal cycling tests defined in Table 4.5.2.1. NX results will then source our thermal design. Success is indicated when NX simulations show passing these test is very likely, and ultimately determined once the CubeSat passes the thermal cycling tests.</li>
</td>
  </tr>
  <tr>
    <td class="tg-0lax">TH-13</td>
    <td class="tg-0lax">The CubeSat must be capable of withstanding the expected thermal environments for all mission phases, which are enveloped by the on-orbit, EVR phase prior to deployment. The expected thermal environments for all phases of the mission leading up to deployment are below in Table 4-3.6-1.</td>
    <td class="tg-0lax">SY-SS17</td>
    <td class="tg-0lax">   
      <li> NX Thermal simulations and thermal chambers to test thermal susbsystem design and sizing</li>
      <li> Success is indicated when CubeSat withstands expected thermal environements in NX thermal simulation results and in thermal chamber testing </li>
</td>
  </tr>
</table>

***

## **Mechanical Constraints from Nanoracks**
The document outlining the constraints can be found [here](http://nanoracks.com/wp-content/uploads/NanoRacks-CubeSat-Deployer-NRCSD-Interface-Definition-Document.pdf).
* Maximum length: 227 mm
* Maximum mass: 3.60 kg
* There must be deployment switches that are either plunger type on the negative z face of the rails, or roller/lever type embedded in the rails
* The CubeSat shall withstand a 1200N force across all rail ends in the Z-axis
* The remove before flight (RBF) pin must be accessible from the positive y face of the deployer. 
* The CubeSat will be launched from a NRCSD, and must have an XYZ coordinate system that matches that of the NRCSD shown below. The positive Z-face of the CubeSat will enter the NRCSD first.

![NRCSD Coordinate System](https://directory.eoportal.org/documents/163813/513727/CubeSatDeployers_Auto3.jpeg)

* The CubeSat shall withstand a deployment velocity of 0.5 to 2 m/s upon ejection from the NRCSD, and a tipoff rate of up to 5 deg./sec/axis.
* The CubeSat will have a center of mass that is within the following range relative to its geometric center: ±2mm in the X- and Y-direction, ±4mm in the Z-direction.
* The CubeSat will have continuous rails in each of its four corners running along the Z-axis. These will be the only interface with the NRCSD. 

#### **The rails must meet the following specifications:**
* The rails will have a width of 6mm
* Rounded edges with a radius of 0.5mm ± 0.1mm
* 2U length of 227mm. 
* The rails will extend in the Z direction a minimum of 2mm beyond the ± Z faces of the CubeSat
* The rail ends will be coplanar with a tolerance of ±0.1mm. 
* The rails will have a hardness equal to or greater than Hard Anodized Aluminum (Rockwell C 65-70). 
* The rails will have a roughness equal to or less than 0.6 micron 

***

### **Design Considerations**
* It is important to design for assembly and  manufacturing, and take into account the mechanical/electrical interface.  
* There must be adequate room for wires, and the bend radii of the wires must be accommodated for.   
* As there are no moving parts after the antenna is deployed, there are not strict zones that mechanical or electrical cannot interfere with.  
* Bolt/nut access for assembly. 
 

***


## Structural Design


## Manufacturing
|      Component     |         Manufacturing Method        |                                                                                                                                                               Reason                                                                                                                                                              |
|:------------------:|:-----------------------------------:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Mounting Plates    | Laser cut, then sheet metal bending | It is easier and quicker to laser cut the thin  material as opposed to milling it. Laser  cutting is cheaper and more accurate than water  jet cutting.                                                                                                                                                                           |
| Rails              | Milling                             | The mounting holes for the plates must be in  specific locations and the outer bend radius is  specified by nanoracks. It will be expensive,  but I don’t know how else to achieve the bend  radius of 0.5 mm. Stock material has a larger  bend radius                                                                           |
| Cover Plates       | Milling                             | They cannot be laser cut due to the different  depths. They should not be hard to mill, just  some what time consuming. This will also  probably be somewhat expensive. - Maybe 3D printing: look into cost and if it is allowed in space. Be sure to consider that  the entire load from the deployer will be on  the rail ends. |
| Solar Panel Plated | Laser cut                           | *Note: Design is not complete so this may change                                                                                                                                                                                                                                                                                  |
## Assembly
**Note:** for all steps use epoxy when inserting bolts to hold bolts in place 

**Steps**
1. Bottom Cover Plate
*  Start the assembly process with the Bottom Cover Plate and placing it face down on a flat surface
2. Threaded Rods 
* Screw in the 4 threaded rods all the way into each corner of the Bottom Cover Plate 
    1. These are important because there will be solar panels that are put on at the end, and you will not have access to the inside to tighten the nuts.  
    2. These go on the holes for the solar panels on the side of the rails with the mounting holes for the other plates so that the square nuts can butt up against the mounting plate tabs so they will not spin even if the glue breaks.  
4. Mount all components to their mounting plates.  
    1. For the -z camera, ensure that it is mounted before the ESP, as the ESP will cover the holes to mount the camera 
    2. It is better practice to hold the bolt head still, and tighten the nut, as this puts less stress on the threads of the bolts.  
    3. Mount the photo sensors to the top and bottom cover plates 
    4. Mount the GPS antenna patch to the bottom cover plate  
5. One layer at a time, mount the plates to the rails. This order is based on what is thought to give easiest access to the most nuts. With this order, the tabs will be accessible for 5/8 of the plates as you are mounting them, allowing the nuts to somewhat easily be tightened. 
    1. Antenna
    2. Top cover plate 
        1. Ensure the wires for the photo sensor are passed through the hole in the antenna. 
    3. Glue the first set of square nuts to the rails for the solar panels.
    4. Camera 1
        1. Attach the wire to the camera first 
    5. Transceiver
        1. Attach the coaxial cable to the transceiver  
        2. Pass it down along the camera as you slide the transceiver along the rails 
        3. Ensure that the cable from the camera gets passed up along the transceiver so it can get plugged into the OBC in the next step.  
    6. OBC
        1. Attach the camera and the photosensor cables.  
        2. Don’t worry about the picoblade 12 connectors to the custom board yet, but attach any other cables that you can. 
        3. Ensure that cables are not being pinched and that their bend radii are being met. Harness where possible.  
        4. Use caution when connecting the PC 104 connectors. 
    7. Engraving 
    8. Glue the next set of square nuts onto the rails and add 3 PC 104 connectors to the OBC 
    9. Add epoxy to the bottom of the engraving plate to prep it to hold the other end of the z magnetorquer. 
    10. Add custom board 1 
        1. Apart from the picoblade connectors to the OBC, connect any wires needed. 
    11. Add a PC 104 connector on custom board 1 
    12. Add custom board 2 
        1. Ensure that it is secured to the bottom of the engraving plate 
    13. Add a PC 104 connector 
    14. Add the ESP and bottom camera plate 
    15. Glue the last set of square nuts onto the rails 
    16. Add the bottom cover plate 
        1. Ensure the GPS antenna and the photosensor are attached first and that their wires are going towards the OBC/custom boards  
        2. Ensure the deployment plungers are in place prior to mounting the plate. 
6. Attach the deployment switches  
    1. **NOTE:** may need to do this before mounting the bottom cover plate.
7. Attach all the wires in the stack.  
    1. Picoblade connectors from OBC to custom boards 
    2. Camera to OBC/custom board 
    3. Antenna to transceiver 
    4. GPS antenna to GPS transceiver 
    5. Solar panels to ESP (and OBC?)
8. Perform all harnessing possible.  
    1. Use wires and staking 
    2. Add staking along the PC104 connectors to ensure they do not come apart during launch. 
9.  Mount the solar panels that do not require the square nuts.
10. Mount the solar panels that require the square nuts 
11. Restrain the antenna into the deployment system. 
 
## Gold Engraving
* Space allocated for the engraving is 55 mm x 55 mm x 5 mm
* The interface with the engraving plate is going to be M3 button head bolts – the length of which will be determined after the height of the engraving is confirmed. Ideally 4 of them, one in each corner.

## Finite Element Analysis
* In Progress.

## CAD Drawing 
![Redesign CubeSat_TunaCan_correctOrientation](https://user-images.githubusercontent.com/35971793/171923480-866f4a4f-1959-4c64-9268-80edd03b2b8e.jpg)





