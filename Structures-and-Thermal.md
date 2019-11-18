## **Contents**
1. [Current Status](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#current-status)
2. [Requirements](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#requirements)
3. [Mechanical Constraints from Nanoracks](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#mechanical-constraints-from-nanoracks)
4. [Things to Consider](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#things-to-consider)
5. [Structural Design](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#structural-design)
    * Axes definition
6. [Manufacturing](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#manufacturing)
7. [Assembly](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#assembly)
8. [Gold Engraving](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#gold-engraving)
9. [Finite Element Analysis](https://github.com/cubesat-project/Project/wiki/Structures-and-Thermal-(Opportunity)#finite-element-analysis)

***

## **Current Status**
* Remove unnecessary ADCS components from structural model (photodiodes and GPS)
* Add tuna can at end opposite to antenna 
* Add solar panel model to structural model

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
    <td class="tg-0lax">STR-01</td>
    <td class="tg-0lax">The structure shall conform to launcher interface specifications</td>
    <td class="tg-0lax">SY-SS16, SY-SS06</td>
    <td class="tg-0lax">By design, by inspection, by review</td>
  </tr>
  <tr>
    <td class="tg-0lax">STR-02</td>
    <td class="tg-0lax">The structure shall be 2U form factor</td>
    <td class="tg-0lax">SY-SS01</td>
    <td class="tg-0lax">By design, by inspection, by review</td>
  </tr>
  <tr>
    <td class="tg-0lax">STR-03</td>
    <td class="tg-0lax">The CubeSat shall survive the launch and deployment environment</td>
    <td class="tg-0lax">SY-SS02, SY-SS16</td>
    <td class="tg-0lax">By design, by inspection, by review</td>
  </tr>
  <tr>
    <td class="tg-0lax">STR-04</td>
    <td class="tg-0lax">The CubeSat shall have remove before flight switches</td>
    <td class="tg-0lax">SY-SS03</td>
    <td class="tg-0lax">By design, by inspection, by review</td>
  </tr>
  <tr>
    <td class="tg-0lax">STR-05</td>
    <td class="tg-0lax">The structure shall house all CubeSat subsystems</td>
    <td class="tg-0lax">SY-SS01</td>
    <td class="tg-0lax">By design, by inspection, by review</td>
  </tr>
  <tr>
    <td class="tg-0lax">STR-06</td>
    <td class="tg-0lax">The structure shall not outgass</td>
    <td class="tg-0lax">SY-SS07</td>
    <td class="tg-0lax">By design, by inspection, by review</td>
  </tr>
  <tr>
    <td class="tg-0lax">STR-07</td>
    <td class="tg-0lax">The CubeSat shall have deployment switches</td>
    <td class="tg-0lax">SY-SS04</td>
    <td class="tg-0lax">By design, by inspection, by review</td>
  </tr>
  <tr>
    <td class="tg-0lax">STR-08</td>
    <td class="tg-0lax">The structure shall meet Nanoracks dimension requirements</td>
    <td class="tg-0lax">SY-SS02</td>
    <td class="tg-0lax">By design, by inspection, by review</td>
  </tr>
  <tr>
    <td class="tg-0lax">STR-09</td>
    <td class="tg-0lax">The CubeSat shall be constructed from 6060 Aluminum </td>
    <td class="tg-0lax">SY-SS21</td>
    <td class="tg-0lax">By design, by inspection, by review</td>
  </tr>
  <tr>
    <td class="tg-0lax">STR-10</td>
    <td class="tg-0lax">The CubeSat shall adhere to integration and testing guidelines</td>
    <td class="tg-0lax">SY-SS14, SY-SS15</td>
    <td class="tg-0lax">By design, by inspection, by review</td>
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
* The CubeSat will be launched from a NRCSD, and must have an XYZ coordinate system that matches that of the NRCSD. The positive Z-face of the CubeSat will enter the NRCSD first.
![NRCSD Coordinate System](https://www.google.com/imgres?imgurl=https%3A%2F%2Fdirectory.eoportal.org%2Fdocuments%2F163813%2F513727%2FCubeSatDeployers_Auto3.jpeg&imgrefurl=https%3A%2F%2Fdirectory.eoportal.org%2Fweb%2Feoportal%2Fsatellite-missions%2Fc-missions%2Fcubesat-concept&docid=dFx0Id3hDynTtM&tbnid=xWkIa33LkG0hpM%3A&vet=10ahUKEwjlmM7En_TlAhVTqJ4KHTnCAKIQMwhPKA4wDg..i&w=457&h=349&bih=754&biw=1536&q=NRCSD%20Coordinate%20System&ved=0ahUKEwjlmM7En_TlAhVTqJ4KHTnCAKIQMwhPKA4wDg&iact=mrc&uact=8)
* The CubeSat shall withstand a deployment velocity of 0.5 to 2 m/s upon ejection from the NRCSD, and a tipoff rate of up to 5 deg./sec/axis.
* The CubeSat will have a center of mass that is within the following range relative to its geometric center: ±2mm in the X- and Y-direction, ±4mm in the Z-direction.
* The CubeSat will have continuous rails in each of its four corners running along the Z-axis. These will be the only interface with the NRCSD. 

#### **The rails are designed to meet the following specifications:**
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
1. Ensure all components are present
2. 
## Gold Engraving
* space allocated for the engraving is 55 mm x 55 mm x 5 mm
* The interface with the engraving plate is going to be M3 button head bolts – the length of which will be determined after the height of the engraving is confirmed. Ideally 4 of them, one in each corner.

## Finite Element Analysis





