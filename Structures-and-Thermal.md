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
10. [CAD Drawings](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#CAD-Drawings)
11. [Thermal](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#Thermal)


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


## **Structural Design**


## Manufacturing
|      Component     |         Manufacturing Method        |                                                                                                                                                               Reason                                                                                                                                                              |
|:------------------:|:-----------------------------------:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Mounting Plates    | Laser cut, then sheet metal bending | It is easier and quicker to laser cut the thin  material as opposed to milling it. Laser  cutting is cheaper and more accurate than water  jet cutting.                                                                                                                                                                           |
| Rails              | Milling                             | The mounting holes for the plates must be in  specific locations and the outer bend radius is  specified by nanoracks. It will be expensive,  but I don’t know how else to achieve the bend  radius of 0.5 mm. Stock material has a larger  bend radius                                                                           |
| Cover Plates       | Milling                             | They cannot be laser cut due to the different  depths. They should not be hard to mill, just  some what time consuming. This will also  probably be somewhat expensive. - Maybe 3D printing: look into cost and if it is allowed in space. Be sure to consider that  the entire load from the deployer will be on  the rail ends. |
| Solar Panel Plated | Laser cut                           | *Note: Design is not complete so this may change                                                                                                                                                                                                                                                                                  |
## **Assembly**
**List of Acronyms**

EPS | Electrical Power System
-- | --
CB2 | Custom Board 2
CB1 | Custom Board 1
OBC | On-Board Computer
UHF | Ultra-High Frequency Transceiver


**Steps**
1. Bottom Cover Plate
    - Start the assembly process with the Bottom Cover Plate and placing it face down on a flat surface
2. Threaded Rods 
    - Screw in the 4 threaded rods all the way into each corner of the Bottom Cover Plate 
3. M3 Nuts: Support for Bottom Camera Mounting Plate
    - Screw M3 nuts on all 4 threaded rods at a height of 17.1 mm from the face of the Bottom Cover Plate 
4. Bottom Camera + Bottom Camera Mounting Plate 
    - Attach the Bottom Camera to the Bottom Camera Mounting Plate via screws
    - Place the Bottom Camera + Bottom Camera Mounting plate assemble through the threaded rods such that it rests on the aforementioned spacers and the Bottom Camera is facing the negative-Z direction.
5. EPS (Electrical Power System)
    - Place the EPS through the threaded rods such that it rests on the Bottom Camera Mounting Plate 
    - Connect PC104(1) pins into female pin holes on EPS
6. M3 Nuts: Support for EPS
    - Screw M3 nuts on all 4 threaded rods such that it touches and holds down the EPS
7. M3 Nuts: Support for CB1 Mounting Plate
    - Screw M3 nuts on all 4 threaded rods at a height of 62.83 mm  from the bottom of the M3 nut to face of the Bottom Cover Plate
8. CB1 Mounting Plate
    - Place the CB1 Mounting Plate through the threaded rods such that it rests of the aforementioned M3 nuts
9. CB1
    - Screw the Permanent Magnet onto the positive-Z face of CB1
    - Place CB1 + Permanent Magnet assembly through the threaded rods such that it rests on the CB1 Mounting Plate and the Permanent Magnet is sticking upwards in the positive-Z direction
    - Connect the pins on the bottom of CB1 into the PC104(1)
    - Connect another PC104(2) into the female pin holes on CB1
10. M3 Nuts: Support for CB1
    - Screw M3 nuts on 3 of the 4 threaded rods such that it touches and holds down CB1
    - Do not place a nut in the bottom-right corner, as this would interfere with the switch that would be eventually placed there 
11. M3 Nuts: Support for CB2 Mounting Plate
    - Screw M3 nuts on all 4 threaded rods at a height of 84.84 mm from the bottom of the M3 nut to face of the Bottom Cover Plate
12. CB2 Mounting Plate
    - Place the CB2 Mounting Plate through the threaded rods (and through the Permanent Magnet) such that it rests of the aforementioned M3 nuts
13. CB2
    - Place CB2 through the threaded rods such that it rests on the CB2 Mounting Plate
    - Connect the pins on the bottom of CB2 into PC104(2)
    - Connect a PC104(3) into the female pin holes on CB2
    - Connect another PC104(4) into the previous PC104(3)
    - Connect another PC104(5) into the previous PC104(4)
14. M3 Nuts: Support for CB2
    - Screw M3 nuts on all 4 threaded rods such that it touches and holds down CB2
15. M3 Nuts: Support for Engraving Mounting Plate
    - Screw M3 nuts on all 4 threaded rods at a height of 122.02 mm from the bottom of the M3 nut to face of the Bottom Cover Plate
16. Engraving + Engraving Mounting Plate
    - Screw the Engraving onto the positive-Z face of the Engraving Mounting Plate
    - Place the Engraving + Engraving Mounting Plate assembly through the threaded rods such that it rests on the aforementioned M3 nuts
17. M3 Nuts: Support for Engraving Mounting Plate
    - Screw M3 nuts on all 4 threaded rods such that it touches and holds down the Engraving Mounting Plate
18. M3 Nuts: Support for OBC Mounting Plate
    - Screw M3 nuts on all 4 threaded rods at a height of 131.34 mm from the bottom of the M3 nut to face of the Bottom Cover Plate
19. OBC Mounting Plate
    - Place the OBC Mounting Plate through the threaded rods such that it rests of the aforementioned M3 nuts
20. OBC
    - Place the OBC through the threaded rods such that it rests on the OBC Mounting Plate
    - Connect the pins on the bottom of the OBC into the PC104(5)
21. M3 Nuts: Support for OBC
    - Screw M3 nuts on all 4 threaded rods such that it touches and holds down the OBC Mounting Plate
22. M3 Nuts: Support for UHF Mounting Plate
    - Screw M3 nuts on all 4 threaded rods at a height of 154.18 mm from the bottom of the M3 nut to face of the Bottom Cover Plate
23. UHF Mounting Plate
    - Place the UHF Mounting Plate through the threaded rods such that it rests of the aforementioned M3 nuts
24. UHF
    - Place the UHF through the threaded rods such that it rests on the UHF Mounting Plate
25. M3 Nuts: Support for UHF
    - Screw M3 nuts on all 4 threaded rods such that it touches and holds down the UHF Mounting Plate
26. Spacers
27. Top Camera + Top Camera Mounting Plate
    - Attach the Top Camera to the Top Camera Mounting Plate via screws
28. M3 Nuts: Support for Top Camera Mounting Plate
    - Screw M3 nuts on all 4 threaded rods at a height of ______ mm from the face of the Bottom Cover Plate 
    - Screw M3 nuts on all 4 threaded rods such that it touches and holds down the Top Camera Mounting plate
29. Antenna Assembly + Antenna Mounting Plate 
    - Attach the Antenna Assembly to the Antenna Mounting Plate via screws 
30. Attaching the Antenna Assembly + Antenna Mounting Plate 
    - Plate the Antenna Assembly + Antenna Mounting Plate over the threaded rods on the top, and slightly unscrew the threaded rods from the Bottom Cover Plate such that they screw into Antenna Mounting Plate
31. Rails
    - Attach switches to rails
32. Solar Panels 

 
## **Gold Engraving**
* Space allocated for the engraving is 55 mm x 55 mm x 5 mm
* The interface with the engraving plate is going to be M3 button head bolts – the length of which will be determined after the height of the engraving is confirmed. Ideally 4 of them, one in each corner.

## **Finite Element Analysis**
* In Progress.

## CAD Drawing 
![Redesign CubeSat_TunaCan_correctOrientation](https://user-images.githubusercontent.com/35971793/171923480-866f4a4f-1959-4c64-9268-80edd03b2b8e.jpg)

## **Thermal**  
**Background**

The CubeSat uses both passive and active thermal control to keep component temperatures within operational and survival ranges. It also features a set of temperature sensors for telemetry. Passive thermal control involves the use of AZ-93 paint to coat the endplates of the CubeSat, allowing it to both efficiently radiate heat from those faces and reflect solar radiation. The Electrical Power System (EPS) batteries use a set of built-in heaters operated by thermostats to keep them from freezing at low temperatures. Additional temperature sensors are incorporated to the solar panels, which will be exposed to direct sunlight.

**Passive Thermal Control**

The thermo-optical properties of the AZ-93 paint, applied to the endplates of the CubeSat, are provided in the table below.

Property | Value
-- | --
Thermal Emissivity | 0.91 +/- 0.02
Solar Absorptivity | 0.15 +/- 0.02

**Active Thermal Control**

The Endurosat EPS battery is equipped with three heaters, drawing 100, 150, and 200 mA. The heater controller turns on heaters as needed to regulate battery temperature using a temperature hysteresis algorithm.

**Temperature Sensors** 

Temperature sensors are located on all thermally critical components of the CubeSat to provide telemetry.

Component | Quantity | Location
-- | -- | --
Solar panels | 4 | On panel backing, one TMP122-EP sensor each.
OBC | 1 | On CPU.
UHF | 1 | Inside unit.
NISA cameras | 6 | Inside cameras, three each.
EPS | 4 | On battery cells, one each.
Total | 16 |  
