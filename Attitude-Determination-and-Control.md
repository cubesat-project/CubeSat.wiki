Information on the Attitude Determination and Control System for both _Spirit_ and _Opportunity_

**Brief Descriptions of Attitude Determination and Control System (ADCS)**

The ADCS will provide accuracy and stability to the spacecraft to ensure mission success. Although there have been other attitude determination and control systems created for other CubeSat projects, the ADCS will be created based on the specifications determined for this specific CubeSat.

------------------------------------------------------------------------------------------------------------------

**Operational Modes:**
1) Detumbling: After the initial release of the CubeSat, the ADCS must be able to stabilize the CubeSat's attitude and bring its velocity to zero.
2) Nominal: When the CubeSat is in orbit, the ADCS must be able to stabilize the CubeSat's attitude.
3) Imaging: Points the camera at a specific point and stabilizes the CubeSat at a certain attitude for imaging purposes.
4) Safe mode: Ensure CubeSat stays power positive, ensure communication with ground (?), prevent momentum acceleration.
5) Data dump: Points the antenna towards ground and stabilizes the CubeSat at a certain attitude to optimize data dump.

------------------------------------------------------------------------------------------------------------------

**Current Tasks:** 
- Selected preliminary sensors:
     - Normal Operation:
          - New Space Sun Sensor - NCSS-SA05 (6):
               - http://www.newspacesystems.com/wp-content/uploads/2018/02/NewSpace-Sun-Sensor_6a.pdf
     - During Eclipse:
          - Precision Navigation & Pointing Gyroscope - 400046-0300 (3):
               - **please note that this model contains all three gyroscopes on one board**
               - https://www.siliconsensing.com/media/1160/crm200-00-0100-132_rev_9.pdf
          - 3-Axis Digital Magnetometer IC (1):
               - https://www.rohm.com/datasheet/BM1422AGMV/bm1422agmv-e
- Selected preliminary actuators:
     - Magnetorquer Rod - NCTR-M002 (3):
          - https://www.cubesatshop.com/wp-content/uploads/2016/06/NewSpace-Magnetorquer-Rod_7b.pdf

- Development of a model to simulate the CubeSat Attitude Determination and Control System during the detumbling operation mode.

**Selected Components**
Gyroscope: Precision Navigation and Pointing Gyroscope, CRM100, Silicon Sensing 
* https://www.siliconsensing.com/media/1158/crm100-00-0100-132_rev_10.pdf
* http://www.radiant.su/files/images/Silicon%20Sensing/crm_100_200.pdf