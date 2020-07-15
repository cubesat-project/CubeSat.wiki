# Nomenclature
**Must:** Denotes an externally imposed requirement.

**Shall:** Denotes an internally imposed requirement, subject to internal changed. 

**May:** Denotes a goal requirement 

# Space Segment
## Structural
<table>
  <tr>
    <th colspan="4">Structure Requirements</th>
  </tr>
  <tr>
    <th>Requirement Number</th>
    <th>Requirement</th>
    <th>Parent Req ID</th>
    <th>Verification Strategy</th>
  </tr>
  <tr>
    <td>STR-01</td>
    <td>The structure shall conform to launcher interface specifications</td>
    <td>SY-SS16, SY-SS06</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>STR-02</td>
    <td>The structure shall be 2U form factor</td>
    <td>SY-SS01</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>STR-03</td>
    <td>The CubeSat shall survive the launch and deployment environment</td>
    <td>SY-SS02, SY-SS16</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>STR-04</td>
    <td>The CubeSat shall have remove before flight switches</td>
    <td>SY-SS03</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>STR-05</td>
    <td>The structure shall house all CubeSat subsystems</td>
    <td>SY-SS01</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>STR-06</td>
    <td>The structure shall not outgass</td>
    <td>SY-SS07</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>STR-07</td>
    <td>The CubeSat shall have deployment switches</td>
    <td>SY-SS04</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>STR-08</td>
    <td>The structure shall meet Nanoracks dimension requirements</td>
    <td>SY-SS02</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>STR-09</td>
    <td>The CubeSat shall be constructed from 6060 Aluminum</td>
    <td>SY-SS21</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>STR-10</td>
    <td>The CubeSat shall adhere to integration and testing guidelines</td>
    <td>SY-SS14, SY-SS15</td>
    <td>By design, by inspection, by review</td>
  </tr>
</table>

[Structural Page](https://github.com/cubesat-project/CubeSat/wiki/Structures-and-Thermal)

## Thermal
<table>
  <tr>
    <th colspan="4">Thermal Requirements</th>
  </tr>
  <tr>
    <th>Requirement Number</th>
    <th>Requirement</th>
    <th>Parent Req ID</th>
    <th>Verification Strategy</th>
  </tr>
  <tr>
    <td>TH-01</td>
    <td>The CubeSat's components shall be shielded from extreme temperatures</td>
    <td>SY-SS17</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>TH-02</td>
    <td>The CubeSat shall utilize solar-rated components</td>
    <td>SY-SS17</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>TH-03</td>
    <td>The Cubesat shall have temperature sensors</td>
    <td>SY-SS17</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>TH-04</td>
    <td>Subsystem components shall remain within operating temperatures when operating</td>
    <td>SY-SS17</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>TH-05</td>
    <td>Subsystem components shall remain within survival temperatures when not operating</td>
    <td>SY-SS17</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>TH-06</td>
    <td>CubeSat temperature levels shall be regulated passively</td>
    <td>SY-SS17</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>TH-07</td>
    <td>The CubeSat's components shall be shielded from harmful radiation where possible</td>
    <td>SY-SS18</td>
    <td>By design, by inspection, by review</td>
  </tr>
</table>

[Thermal Page](https://github.com/cubesat-project/CubeSat/wiki/Structures-and-Thermal)

## Attitude Determination and Control
<table>
  <tr>
    <th colspan="4">ADCS Requirements</th>
  </tr>
  <tr>
    <th>Requirement Number</th>
    <th>Requirement</th>
    <th>Parent Req ID</th>
    <th>Verification Strategy</th>
  </tr>
  <tr>
    <td>ADCS-01</td>
    <td>The CubeSat shall have pointing accuracy of [10] degrees</td>
    <td>SY-SS11</td>
    <td>By design, by review, by inspection</td>
  </tr>
  <tr>
    <td>ADCS-02</td>
    <td>The CubeSat shall nominally rotate on it's axis to maintain temperature uniformity</td>
    <td>SY-SS11</td>
    <td>By design, by review, by inspection</td>
  </tr>
  <tr>
    <td>ADCS-03</td>
    <td>The CubeSat shall have sun sensing capabilities</td>
    <td>SY-SS10, SY-SS12</td>
    <td>By design, by review, by inspection</td>
  </tr>
  <tr>
    <td>ADCS-04</td>
    <td>The CubeSat shall be able to detumble within two orbits</td>
    <td>SY-SS11</td>
    <td>By design, by review, by inspection</td>
  </tr>
  <tr>
    <td>ADCS-05</td>
    <td>The CubeSat shall be able to determine it's pointing vector to [x] accuracy</td>
    <td>SY-SS10</td>
    <td>By design, by review, by inspection</td>
  </tr>
  <tr>
    <td>ADCS-06</td>
    <td>The CubeSat shall be able to control it's attitude to [x] accuracy</td>
    <td>SY-SS11</td>
    <td>By design, by review, by inspection</td>
  </tr>
  <tr>
    <td>ADCS-07</td>
    <td>The ADCS system shall read data from the gyroscope, solar panels, and magentic compass</td>
    <td>SY-SS10, SY-SS11</td>
    <td>By design, by review, by inspection</td>
  </tr>
</table>

[ADCS Page](https://github.com/cubesat-project/CubeSat/wiki/Attitude-Determination-and-Control)

## On Board Data Handling  
<table>
  <tr>
    <th colspan="4">OBC Requirements</th>
  </tr>
  <tr>
    <th>Requirement Number</th>
    <th>Requirement</th>
    <th>Parent Req ID</th>
    <th>Verification Strategy</th>
  </tr>
  <tr>
    <td>OBC-01</td>
    <td>The on board computer shall interface with all other subsystems</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>OBC-02</td>
    <td>The on board computer shall have enough ports and buses to accommodate all other subsystems</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>OBC-03</td>
    <td>The on board computer shall have a processor capable of handling the most computationally expensive task of the flight software</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>OBC-04</td>
    <td>The on board computer shall have a real time operating system for the mission</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>OBC-05</td>
    <td>The on board computer shall have at least 2MB of flash memory to load and run the flight software and the bootloader.</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>OBC-06</td>
    <td>The on board computer shall have enough data storage capacity to store at least one image to be downlinked and housekeeping data for up to [x] days of operations.</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </
  <tr>
    <td>OBC-07</td>
    <td>The on board computer shall be able to update its flight software</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>OBC-08</td>
    <td>The flight software shall handle concurrent inputs from all other subsystems</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>OBC-09</td>
    <td>The flight software shall handle concurrent outputs to all other subsystems</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </tr>
<tr>
    <td>OBC-xx</td>
    <td>The flight software shall have a Watchdog Timer to detect faults and allow for system recovery</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>OBC-10</td>
    <td>Bootloader must be able to load the appropriate program image into the program memory</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>OBC-11</td>
    <td>Bootloader must be able to check integrity of program memory as well as RAM</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>OBC-12</td>
    <td>Bootloader must be able to recover from software faults</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>OBC-13</td>
    <td>Bootloader must be able to communicate with the ground station to receive updated program image packets</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>OBC-14</td>
    <td>Bootloader must be able to assess the integrity of each packet before writing them into the flash memory</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>OBC-15</td>
    <td>Bootloader must be able to assess the integrity of the whole program image</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>OBC-16</td>
    <td>Bootloader must be able to write the program image into the program memory</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>OBC-17</td>
    <td>Bootloader must be able to jump into the program memory to begin operations</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </tr>
</table>

[OBDH Page](https://github.com/cubesat-project/CubeSat/wiki/Onboard-Data-Handling)

## Communications 
<table>
  <tr>
    <th colspan="4">COMMs Requirements</th>
  </tr>
  <tr>
    <th>Requirement Number</th>
    <th>Requirement</th>
    <th>Parent Req ID</th>
    <th>Verification Strategy</th>
  </tr>
  <tr>
    <td>COM-01</td>
    <td>The CubeSat shall be able to communicate with ground stations</td>
    <td>SY-GR07</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>COM-02</td>
    <td>The CubeSat shall downlink [5] minimum pictures to ground</td>
    <td>SY-PA04</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>COM-03</td>
    <td>The CubeSat shall receive commands</td>
    <td>SY-GR08, SY-SS08</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>COM-04</td>
    <td>The CubeSat shall downlink telemetry</td>
    <td>SY-GR09, SY-SS09</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>COM-05</td>
    <td>The CubeSat shall be able to receive data and talk to ground station</td>
    <td>SY-GR08</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>COM-06</td>
    <td>The CubeSat must adhere to licensing restrictions</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>COM-07</td>
    <td>The CubeSat must not deploy the antenna within the first 30 minutes of deployment</td>
    <td>SY-SS31</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>COM-08</td>
    <td>The CubeSat shall communicate via the AX.25 protocol</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>COM-09</td>
    <td>The CubeSat shall turn off transmitter upon request from Grounstation</td>
    <td></td>
    <td>By design, by inspection, by review</td>
  </tr>
</table>

[Communications Page](https://github.com/cubesat-project/CubeSat/wiki/Space-Communications)

## Payload 
<table>
  <tr>
    <th>Payload Requirements</th>
    <th></th>
    <th></th>
    <th></th>
  </tr>
  <tr>
    <th>Requirement Number</th>
    <th>Requirement</th>
    <th>Parent Req ID</th>
    <th>Verification Strategy</th>
  </tr>
  <tr>
    <td>PAY-01</td>
    <td>The payload shall turn on early (how early?)</td>
    <td>SY-PA02</td>
    <td>by design, by inspection, by review</td>
  </tr>
  <tr>
    <td>PAY-02</td>
    <td>The payload shall take pictures</td>
    <td>SY-SS19</td>
    <td>by design, by inspection, by review</td>
  </tr>
  <tr>
    <td>PAY-04</td>
    <td>The payload shall send images to OBC</td>
    <td>SY-SS20</td>
    <td>by design, by inspection, by review</td>
  </tr>
  <tr>
    <td>PAY-05</td>
    <td>Images shall be stored in camera RAM</td>
    <td>SY-SS20</td>
    <td>by design, by inspection, by review</td>
  </tr>
</table>

[Payload Page](https://github.com/cubesat-project/CubeSat/wiki/Canadensys-VR-Camera)

## Power 
<table>
  <tr>
    <th colspan="4">Power Requirements</th>
  </tr>
  <tr>
    <th>Requirement Number</th>
    <th>Requirement</th>
    <th>Parent Req ID</th>
    <th>Verification Strategy</th>
  </tr>
  <tr>
    <td>POW-01</td>
    <td>Power shall be supplied to all subsystems</td>
    <td>SY-SS13</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>POW-02</td>
    <td>Power shall be generated by the solar panels</td>
    <td>SY-SS13</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>POW-03</td>
    <td>The CubeSat shall have a remove before flight pin</td>
    <td>SY-SS03</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>POW-04</td>
    <td>The CubeSat shall contain a 30 minute power on circuit</td>
    <td>SY-SS05</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>POW-05</td>
    <td>Power shall be regulated to subsystems</td>
    <td>SY-SS13</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>POW-06</td>
    <td>Power consumption shall be monitored</td>
    <td>SY-SS13</td>
    <td>By design, by inspection, by review</td>
  </tr>
  <tr>
    <td>POW-07</td>
    <td>The CubeSat shall remain power positive over it's mission</td>
    <td>SY-SS13</td>
    <td>By design, by inspection, by review</td>
  </tr>
</table>

[Power Page](https://github.com/cubesat-project/CubeSat/wiki/Electrical-Power)

# Ground Segment
## Ground Station
<table>
  <tr>
    <th colspan="4">Ground Station Requirements</th>
  </tr>
  <tr>
    <td>Requirement #</td>
    <td>Requirement</td>
    <td>Parent Req ID</td>
    <td>Verification Strategy</td>
  </tr>
  <tr>
    <td>GR-01</td>
    <td>The ground station shall survive expected London Ontario inclement weather</td>
    <td>SY-GR04</td>
    <td></td>
  </tr>
  <tr>
    <td>GR-02</td>
    <td>The ground station shall estimate the CubeSat's orbit</td>
    <td>SY-GR01</td>
    <td></td>
  </tr>
  <tr>
    <td>GR-03</td>
    <td>The ground station shall send and receive messages with the CubeSat</td>
    <td>SY-GR01</td>
    <td></td>
  </tr>
  <tr>
    <td>GR-04</td>
    <td>The ground station shall have pointing accuracy of [3] degrees</td>
    <td>SY-GR02, SY-GR03</td>
    <td></td>
  </tr>
  <tr>
    <td>GR-05</td>
    <td>The ground station shall be licensed</td>
    <td>SY-GR02, SY-GR03</td>
    <td></td>
  </tr>
  <tr>
    <td>GR-06</td>
    <td>The ground station shall have remote access capability</td>
    <td></td>
    <td></td>
  </tr>
</table>

[Groundstation Page](https://github.com/cubesat-project/CubeSat/wiki/Ground-Station)

# Parent Requirements 
[System Requirements](https://github.com/cubesat-project/CubeSat/wiki/System-Requirements#system-requirements)

# Children Requirements
* None available YET.
