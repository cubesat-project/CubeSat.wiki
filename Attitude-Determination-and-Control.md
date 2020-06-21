# Attitude Determination and Control

## **Brief Descriptions of Attitude Determination and Control System (ADCS)**

The ADCS will provide accuracy and stability to the spacecraft to ensure mission success. Although there have been other attitude determination and control systems created for other CubeSat projects, the ADCS will be created based on the specifications determined for this specific CubeSat.

------------------------------------------------------------------------------------------------------------------

## **Operational Modes:**
1) Detumbling: After the initial release of the CubeSat, the ADCS must be able to stabilize the CubeSat's attitude and bring its velocity to zero.
2) Nominal: When the CubeSat is in orbit, the ADCS must be able to stabilize the CubeSat's attitude.
3) Imaging: Points the camera at a specific point and stabilizes the CubeSat at a certain attitude for imaging purposes.
4) Safe mode: Ensure CubeSat stays power positive, ensure communication with ground (?), prevent momentum acceleration.
5) Data dump: Points the antenna towards ground and stabilizes the CubeSat at a certain attitude to optimize data dump.

------------------------------------------------------------------------------------------------------------------

## **Current Tasks:** 
- Develop pointing algorithm
- Develop a model to simulate the CubeSat Attitude Determination and Control System during the operation modes.
- Manufacture Magnetorquer Rods

------------------------------------------------------------------------------------------------------------------

## **Selected Components**

### Gyroscope: Silicon Sensing Three-axis PinPoint® gyro evaluation board (CRM100 & 2x CRM200)
* Default measurement range of ±75º/s 
* Part Number: 400046-0300
* https://www.siliconsensing.com/media/1158/crm100-00-0100-132_rev_10.pdf
* http://www.radiant.su/files/images/Silicon%20Sensing/crm_100_200.pdf

### Magnetorquer 
* Manufactured in house with parameters: 

| Parameter               | Value    | Units         |
|-------------------------|----------|---------------|
| Core Length             | 50.0     | mm            |
| Core Radius             | 2.543    | mm            |
| Wire Gauge              | 32       | AWG           |
| Wire Diameter           | 2.0      | mm            |
| Wire Length             | 101.067  | m             |
| Number of Turns         | 163      | turns / layer |
| Number of Layers        | 23       | layers        |
| Demagnetizing Factor    | 0.0211   | N/A           |
| Magnetic Dipole Moment  | 0.7455   | A/m2          |

* Selected wire is enameled copper magnet wire:

| Specification  |   Value   | Units |
|----------------|:---------:|:-----:|
| Part Number    | 32SNSP.5  |  n/a  |
| Cost           |   12.57   |  $CAD |
| AWG            |    32     |  n/a  |
| Wire Length    |   762.6   |   m   |
| Wire Diameter  |  0.2305   |   mm  |
| Resistivity    |  1.68e-8  |   Ωm  |
| Density        |   8960    | kg/m3 |

* Selected core material is Nickel-Iron alloy 79Ni-4Mo-Fe

| Material     | Density (kg/m3)  | Max. Permeability  | Coercive Force A/m |
|--------------|------------------|--------------------|--------------------|
| 79Ni-4Mo-Fe  | 8750             | 4e5 – 1e6          | 0.3 – 0.398        |

### Three-Axis Digital Compass
*Two-three axis digital compasses are included on the OBC as peripherals. The two compasses are placed on
opposite sides of the OBC
*Measure direction and magnitude of Earth’s magnetic field. 