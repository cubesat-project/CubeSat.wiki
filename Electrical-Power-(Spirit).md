# **Electrical Power System for Spirit**
***

## Table of Contents
[1. Current Focus](#Current-Focus)

[2. Interaction Diagram](#Interaction-Diagram)

[3. EPS Component Facts](#EPS-Component-Facts)

[4. Power Budget](#Power-Budget)

[5. Operational Mode Power Demands](#Operational-Mode-Power-Demands)

[6. Power Profile](#Power-Profile)
***


## **Current Focus**
* Investigating BOL & EOL efficiencies and their effects on power generation over time
* Operating temperature affect on battery
* Decaying orbit of CubeSat and Orientation after detumbling
* Solar panel (customized vs pre-purchased design)


## **Interaction Diagram**

The following is a high-level flowchart of the interactions between subsystems in the Spirit CubeSat. 

![flowchart of subsystem interactions](https://github.com/cubesat-project/CubeSat/blob/master/EPS%20--%20Spirit/flowchart.png)

## **EPS Component Facts**

|  Components | Composition | BOL Efficiency | Power Rating   |  Mass (g) | Dimensions (mm) |  Operating Temperature (deg C) |  Operating Voltage (V)  |  Cost ($CAD)  | Product Link  |  Notes  |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |  :---: |  :---: | :---: |
| Solar Panels | GaAs  | 30%  | 4.6 W  | 100 x2 (2U) 40 x4 (1U)  | 82.5 x 196 x 2.4  | -55 to 125  |  3.0   |  $5,900  | https://www.cubesatshop.com/product/single-cubesat-solar-panels/ |           |
| Battery  | Lithium Ion  | 95%  | 40.0 Whr  | 335  | 95 x 90 x 17.25  |  Charging: 0 to 45/ Discharging: -20 to 60  |  7.6  |  $3,900  | https://www.clyde.space/products/49-40whr-cubesat-battery  |  5200 mAh Capacity  |
| Power Management Unit  | Cu, Radiation hardened  | 90-95%  | 3Ah , 11Wh for battery  | 80  | 96 x 90 x 13  |  -40 to 85  |  3.3, 3.7 , 5.0, 12.0  |  $6,700  |  https://www.cubesatshop.com/product/crystalspace-p1u-vasik/  |  Power consumption 11 mWh
***

## **Power Budget**
The following is a summary of the power each subsystem uses while active on the CubeSat. The power generation varies while in sunlight due rotation but the estimated range is between **3.45W - 5.75W**.

|  Subsystem | Voltage (V) | Active Current (mW) | Active Power (mW)  |
| :---: | :---: | :---: | :---: |
| OBDH | 3.3 | 167 | 550 |
| ADCS| 5.0 | 69 | 343 |
| COMM | 5.0 | 1000 | 5000 |
| Payload | 3.3 | 1818 | 6000 |

## **Operational Mode Power Demands**
The following are the peak power demands based on the operational mode of the CubeSat. Currently neglects any power required by the electrical power system on its own.

|    | **Nominal (mW)** | **COMM (mW)**  | **Imaging (mW)**  | **Safe (mW)** |  **Eclipse (mW)**  |
| :---: | :---: | :---: | :---: | :---: | :---: | 
| [Transciever](https://www.satlab.com/products/srs-3/)| 550 | 5000 | 550 |  550  |  0  | 
| [On-board Computer](https://www.cubesatshop.com/product/isis-on-board-computer/) | 550 | 550 | 550 |  550  |  550 | 
| [Magnetorquer](https://www.cubesatshop.com/wp-content/uploads/2016/06/NewSpace-Magnetorquer-Rod_7b.pdf) | 0 | 200 | 200 | 0  |  0  |  
| [Sun Sensor](http://www.newspacesystems.com/wp-content/uploads/2018/02/NewSpace-Sun-Sensor_6a.pdf) | 130 | 130 | 130 | 0  |  0  | 
| [Magneometer](https://www.rohm.com/datasheet/BM1422AGMV/bm1422agmv-e) | 1  |  1  |  1  |  0  |  0  | 
| [Gyroscope](https://www.siliconsensing.com/media/1160/crm200-00-0100-132_rev_9.pdf)  | 0  | 12  | 12  |  0  |  0  | 
| [Camera 1](https://github.com/cubesat-project/CubeSat/wiki/Canadensys-VR-Camera)  | 500 | 500 | 3000 | 0  | 500 |  
| [Camera 2](https://github.com/cubesat-project/CubeSat/wiki/Canadensys-VR-Camera)  | 500 | 500 | 3000 | 0  | 500 |  
| **Total**  | **2231** | **6893** | **7443** | **1100** | **1550** |  


### **Power Profile**
* In the process of modelling the selected battery.