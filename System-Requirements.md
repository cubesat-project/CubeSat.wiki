# Nomenclature
**Must:** Denotes an externally imposed requirement.

**Shall:** Denotes an internally imposed requirement, subject to internal changed. 

**May:** Denotes a goal requirement 

# System Requirements
<table>
  <tr>
    <th colspan="4">System Requirements</th>
  </tr>
  <tr>
    <th colspan="4">Space Segment Requirements</th>
  </tr>
  <tr>
    <th>Requirement Number</th>
    <th>Requirement</th>
    <th>Parent Req ID</th>
    <th>Verification Strategy</th>
  </tr>
  <tr>
    <td>SY-SS01</td>
    <td>The CubeSat shall be a 2U form factor</td>
    <td>MR-OP06</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS02</td>
    <td>The CubeSat must comply with Nanoracks deployment specifications</td>
    <td>MR-OP06, MR-PR07, MR-PR08</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS03</td>
    <td>The CubeSat must have a remove before flight pin</td>
    <td>MR-OP06</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS04</td>
    <td>The CubeSat must have deployment switches</td>
    <td>MR-OP06</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS05</td>
    <td>The CubeSat must have a 30-minute timer circuit</td>
    <td>MR-OP06</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS06</td>
    <td>The CubeSat must provide a bill-of-materials to Nanoracks</td>
    <td>MR-OP06</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS07</td>
    <td>The CubeSat must comply with outgassing specifications</td>
    <td>MR-OP06</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS08</td>
    <td>The CubeSat shall receive and execute time-tagged telecommands</td>
    <td>MR-OP03</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS09</td>
    <td>The CubeSat shall transmit time-tagged telemetry</td>
    <td>MR-OP13, MR-OP14, MR-OP09</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS10</td>
    <td>The CubeSat shall determine its pose</td>
    <td>MR-OP01</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS11</td>
    <td>The CubeSat shall control its pose</td>
    <td>MR-OP01</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS12</td>
    <td>The CubeSat shall determine its orbital position</td>
    <td>MR-OP01, MR-OP11</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS13</td>
    <td>The CubeSat shall provide enough power to operate all mission modes throughout its mission life</td>
    <td>MR-OP04, MR-OP05</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS14</td>
    <td>The CubeSat shall survive the test environment</td>
    <td>MR-OP04, MR-OP05</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS15</td>
    <td>The CubeSat shall survive the integration environment</td>
    <td>MR-OP04, MR-OP05</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS16</td>
    <td>The CubeSat shall survive the launch environment</td>
    <td>MR-OP04, MR-OP05</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS17</td>
    <td>The CubeSat shall survive the low earth orbit thermal environment</td>
    <td>MR-OP04, MR-OP05</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS18</td>
    <td>The CubeSat shall survive the low earth orbit radiation environment</td>
    <td>MR-OP04, MR-OP05</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS19</td>
    <td>The CubeSat shall facilitate integration of two Canadensys nano VR cameras</td>
    <td>MR-SC01</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS20</td>
    <td>The CubeSat shall facilitate transmission of images from the camera to the ground</td>
    <td>MR-SC03</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS21</td>
    <td>The CubeSat shall safely re-enter atmosphere and burn up</td>
    <td>MR-OP08</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS22</td>
    <td>The CubeSat must have a launch mass less that 3.6kg</td>
    <td>MR-PR07</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS23</td>
    <td>The CubeSat shall be operated in a LEOP &amp; Checkout phase and a nominal phase</td>
    <td>MR-PR07, MR-OP06</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS24</td>
    <td>The CubeSat and its components shall be designed and manufactured to meet system requirements for a minimum operational lifespace of 6 months</td>
    <td>MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS25</td>
    <td>The CubeSat components shall be designed or selected to prevent undesired electromagnetic effects</td>
    <td>MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS26</td>
    <td>The CubeSat shall always be in one of the following operations: Launch Mode; Deployment Mode; Detumble Mode; Safe Mode; Eclipse Mode; Communications Mode; Imaging Mode; and Nominal Mode</td>
    <td>MR-OP06</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS27</td>
    <td>The CubeSat shall be delivered to the launch provider in Launch Mode</td>
    <td>MR-PR07, MR-OP06</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS28</td>
    <td>The CubeSat shall exit Launch Mode into Deployment mode upon deployment from ISS</td>
    <td>MR-PR07, MR-OP06</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS29</td>
    <td>The CubeSat transition to Deployment Mode shall trigger a 30 minute timer.</td>
    <td>MR-PR07, MR-OP06</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS30</td>
    <td>The VR cameras may switch on to begin imagining during Deployment Mode as a goal</td>
    <td>MR-OP07</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS31</td>
    <td>The CubeSat shall deploy its antenna following the 30 minute delay</td>
    <td>MR-PR07, MR-OP06</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS32</td>
    <td>The CubeSat shall bootup the OBC during Deployment Mode</td>
    <td>MR-OP02, MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS33</td>
    <td>The CubeSat shall exist Deployment Mode into Detumble Mode following the antenna deployment</td>
    <td>MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS34</td>
    <td>The CubeSat shall minimize its initial rotation rates during Detumble Mode</td>
    <td>MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS35</td>
    <td>The CubeSat shall control its pose to face its solar panels towards the sun during Detumble Mode</td>
    <td>MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS36</td>
    <td>The CubeSat shall respond to TC with TM during Detumble Mode</td>
    <td>MR-OP02, MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS37</td>
    <td>The CubeSat shall exit Detumble Mode into Nominal Mode through TC</td>
    <td>MR-OP02, MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS38</td>
    <td>The CubeSat shall enter Safe Mode either through TC or through detection of an onboard anamoly</td>
    <td>MR-OP02, MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS39</td>
    <td>The CubeSat shall exit Safe Mode into Detumble Mode through TC</td>
    <td>MR-OP02, MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS40</td>
    <td>The CubeSat shall enter Imagining Mode through time-tagged TC</td>
    <td>MR-OP02, MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS41</td>
    <td>The CubeSat shall exit Imaging Mode into Nominal Mode through time-tagged TC</td>
    <td>MR-OP02, MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS42</td>
    <td>The CubeSat shall enter Communications Mode through time-tagged TC</td>
    <td>MR-OP02, MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS43</td>
    <td>The CubeSat shall exit Communications Mode into Nominal Mode through time-tagged TC</td>
    <td>MR-OP02, MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS44</td>
    <td>The CubeSat shall enter Eclipse Mode either automatically or through time-tagged TC</td>
    <td>MR-OP02, MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS45</td>
    <td>The CubeSat shall exit Eclipse Mode into Nominal Mode either automatically or through time-tagged TC</td>
    <td>MR-OP02, MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS46</td>
    <td>The CubeSat shall function autonomously for a maximum of 7 days without intervention from MC</td>
    <td>MR-OP02, MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS47</td>
    <td>The CubeSat shall detect onbaord anamolies</td>
    <td>MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS48</td>
    <td>The CubeSat shall provide pointing accuracy of 15 degrees for the solar panel aligned with the normal to the sun vector</td>
    <td>MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS49</td>
    <td>The CubeSat shall have a centre of mass within 2cm of the of centre of volume</td>
    <td>MR-PR07</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS50</td>
    <td>The CubeSat configuration shall be such that no unit be subjected to loading beyond the limits stated in its specification</td>
    <td>MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS51</td>
    <td>The CubeSat shall store up to 10 days of housekeeping data as a minimum</td>
    <td>MR-OP14</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS52</td>
    <td>The CubeSat flight software shall be reprogrammable in orbit</td>
    <td>MR-OP04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS53</td>
    <td>The CubeSat power system shall be sized for an expected EOL of 12 months</td>
    <td>MR-OP05</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS54</td>
    <td>The CubeSat system shall be designed for ground-based testability</td>
    <td>MR-PR03, MR-PR04, MR-PR05, MR-PR06</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-SS55</td>
    <td>The CubeSat system shall be designed with ease of assembly and integration in mind</td>
    <td>MR-PR03, MR-PR04, MR-PR05, MR-PR06</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <th colspan="4">Payload Requirements</th>
  </tr>
  <tr>
    <td>SY-PA01</td>
    <td>The VR cameras shall have a bill of materials to provide the launch provider</td>
    <td>MR-OP01</td>
    <td>By review</td>
  </tr>
  <tr>
    <td>SY-PA02</td>
    <td>The VR cameras may switch on upon deployment from ISS as a goal</td>
    <td>MR-OP07, MR-OP10</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-PA03</td>
    <td>The VR cameras shall be operable on a time-tagged queue</td>
    <td>MR-OP10</td>
    <td>By design</td>
  </tr>
  <tr>
    <td>SY-PA04</td>
    <td>One image shall be two semi-spherical images stitched together on the ground</td>
    <td>MR-SC05, MR-SC06, MR-SC07, MR-OP10</td>
    <td>By design</td>
  </tr>
  <tr>
    <td>SY-PA05</td>
    <td>The CubeSat shall integrate an Inuit engraving</td>
    <td>MR-PR09</td>
    <td>by design, by inspection, by review</td>
  </tr>
  <tr>
    <th colspan="4">Ground Segment</th>
  </tr>
  <tr>
    <td>SY-GR01</td>
    <td>The Western-based ground station shall be capable of two-way communication with the CubeSat.</td>
    <td>MR-OP02</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-GR02</td>
    <td>The ground station shall transmit at UHF frequencies as specified by licence</td>
    <td>MR-OP12</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-GR03</td>
    <td>The ground station shall receive at UHF frequencies as specified by licence</td>
    <td>MR-OP12</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-GR04</td>
    <td>The Western-based ground station shall survive nominal London Ontario weather</td>
    <td>MR-OP02</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-GR05</td>
    <td>The Western-based ground station shall be compatible with other CCP CubeSats operating with similar communications license bands</td>
    <td>MR-OP02</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-GR06</td>
    <td>The CubeSat shall be operated using a Mission Control software interface</td>
    <td>MR-PR01</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-GR07</td>
    <td>The Mission Control software shall interface with the ground station</td>
    <td>MR-PR01</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-GR08</td>
    <td>The Mission Control software shall allow an operator to generate a sequence of time-tagged telecommands</td>
    <td>MR-PR01</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-GR09</td>
    <td>The Mission Control software shall display time-tagged telemetry</td>
    <td>MR-OP14</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-GR10</td>
    <td>The Ground Segment shall plan, prepare, and execute the operations of the CubeSat during all mission phases and operating modes</td>
    <td>MR-OP02, MR-OP03</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-GR11</td>
    <td>The Mission Control software shall transfer all TM and payload data to data storage</td>
    <td>MR-SC08, MR-SC09, MR-SC10, MR-SC11, MR-SC12, MR-SC13</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-GR12</td>
    <td>The Ground Station shall have a tracking angle rate of up to 1°/sec (TBC)</td>
    <td>MR-OP01</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-GR13</td>
    <td>The Ground Segment shall maintain an updated CubeSat orbit estimate</td>
    <td>MR-OP01</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-GR14</td>
    <td>The Ground Segment shall coordinate with project management to implement the outreach plan</td>
    <td>MR-SC04</td>
    <td>By design, by inspection</td>
  </tr>
  <tr>
    <td>SY-GR15</td>
    <td>The Ground Segment shall coordinate with project management to implement the imaging plan</td>
    <td>MR-SC08, MR-SC09, MR-SC10, MR-SC11, MR-SC12, MR-SC13, MR-OP10</td>
    <td>By design, by inspection</td>
  </tr>
</table>

# Parent Requirements
[Mission Requirements](https://github.com/cubesat-project/CubeSat/wiki/Mission-Requirements)
# Children Requirements
## Space Segment
[Structural Requirements](https://github.com/cubesat-project/CubeSat/wiki/Subsystem-Requirements#structural)

[Thermal](https://github.com/cubesat-project/CubeSat/wiki/Subsystem-Requirements#thermal)

[Attitude Determination and Control](https://github.com/cubesat-project/CubeSat/wiki/Subsystem-Requirements#attitude-determination-and-control)

[On Board Data Handling](https://github.com/cubesat-project/CubeSat/wiki/Subsystem-Requirements#on-board-data-handling)

[Communication](https://github.com/cubesat-project/CubeSat/wiki/Subsystem-Requirements#communications)

[Payload](https://github.com/cubesat-project/CubeSat/wiki/Subsystem-Requirements#payload)

[Power](https://github.com/cubesat-project/CubeSat/wiki/Subsystem-Requirements#power)

## Ground Segment
[Ground Station](https://github.com/cubesat-project/CubeSat/wiki/Subsystem-Requirements#ground-station)

# Requirements Document
[Rev 0](https://github.com/cubesat-project/CubeSat/blob/master/Systems/Requirements/Requirements_WAC_Rev0.xlsx)