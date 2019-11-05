1. 1. Information on the Electrical Power System for Opportunity
# Budget

* Nominal

Subsystem | Component | Power [mW] | Time [h] | Energy [mWh] 
-----|------|-----|-----|-----
COMMS | Transceiver | 82.5 | 0.85 | 70 |
C&DH | OB  | 700 | 0.85 | 594 |
ADCS | Magnetorquer x3 | 600 | 0.85 | 509 |
ADCS | Gyroscope x3 | 12 | 0.85 | 10 |
Payload | Camera x2  | 3000 | 0.00 | 0 |
Power | EPS | 75 | 0.85 | 64 |
Power | Solar Panels (Production) | 5631 | 0.85 | 4786.35 |
| | | |**Consumed** | 1247
| | | |**Produced** | 3350

* Transmitting

Subsystem | Component | Power [mW] | Time [h] | Energy [mWh] 
-----|------|-----|-----|-----
COMMS | Transceiver | 1362 | 0.15 | 172.5 |
C&DH | OB  | 700 | 0.15 | 105 |
ADCS | Magnetorquer x3 | 600 | 0.15 | 90 |
ADCS | Gyroscope x3 | 12 | 0.15 | 1.8 |
Payload | Camera x2  | 3000 | 0.00 | 0 |
Power | EPS | 75 | 0.15 | 11 |
Power | Solar Panels (Production) | 5631 | 0.15 | 591.3 |
| | | |**Consumed** | 380
| | | |**Produced** | 413

* Imaging

Subsystem | Component | Power [mW] | Time [h] | Energy [mWh] 
-----|------|-----|-----|-----
COMMS | Transceiver | 82.5 | 0.001 | 0.0825 |
C&DH | OB  | 700 | 0.001 | 0.7 |
ADCS | Magnetorquer x3 | 600 | 0.001 | 0.6 |
ADCS | Gyroscope x3 | 12 | 0.001 | 0.012 |
Payload | Camera x2  | 3000 | 0.001 | 3 |
Power | EPS | 75 | 0.001 | 0.075 |
Power | Solar Panels (Production) | 5631 | 0.001 | 5.631 |
| | | |**Consumed** | 4.47
| | | |**Produced** | 3.94

* Eclipse

Subsystem | Component | Power [mW] | Time [h] | Energy [mWh] 
-----|------|-----|-----|-----
COMMS | Transceiver | 82.5 | 0.35 | 28.8 |
C&DH | OB  | 700 | 0.35 | 245 |
ADCS | Magnetorquer x3 | 600 | 0.35 | 210 |
ADCS | Gyroscope x3 | 12 | 0.35 | 4.2 |
Payload | Camera x2  | 3000 | 0.00 | 0 |
Power | EPS | 75 | 0.35 | 26 |
Power | Solar Panels (Production) | 5631 | 0.00 | 0 |
| | | |**Consumed** | 514
| | | |**Produced** | 0



# Current Status
* [Power Model](https://github.com/cubesat-project/CubeSat/tree/master/EPS%20--%20Opportunity) is being iterated
* [Power Budget](https://github.com/cubesat-project/CubeSat/tree/master/EPS%20--%20Opportunity) iterations being made as new data is sent in 

***

# Parts List
## Solar Panels
[**[Solar Panel](https://cdn5.endurosat.com/modules-datasheets/Solar-Panel_1U_User_Manual_Rev1_5.pdf?fbclid=IwAR1ou6TspWIHuNfzwL2b905v_pi7o193VKCsXUj6App899TBLMAUjISv73c) Specifications**]

### General Info 
* Each panel has two solar cells on it, and a total of 16 cells will be used. Therefore, 8 panels will be used on the CubeSat. Of the 8 panels, 7 will be regular X/Y panels, and 1 will be X/Y RBF (it contains the release before flight pin) 
* Power Generation: Each Panel can generate a maximum of 2.4 W. At best case, we would have 4 panels facing the sun at a 45o angle and this would generate 6.788 W
* Weight: 44g (for X/Y Panel) 45 g (for X/Y RBF Panel) 
* Total Weight: 353 g
* Temperature Range: -55 C to 125 C
* Size: 86.2 x 98 mm 

## EPS Board (PCB and Battery)
[**[EPS Board](https://cdn4.endurosat.com/modules-datasheets/EPS_User_Manual_Rev1.2.pdf?fbclid=IwAR16ief9wC0X8B3IGDzNao46ZtdYAXD_1In4VRBQMbXZvTFkPfq9X5uXR7U) Specifications**]

### General Info
* Mass: 198 g (including one battery pack – 278 g including two battery packs)
* Temperature limits: -40 C to 150 C
* Battery: 10.4 Wh (for one battery pack) 
* Bus Voltage: 3.3 or 5 V
* Size: 90.2 x 95.9 x 21.2 mm 

***

***Note:** As teams come up with design details, it is important to consult with the EPS team to ensure enough power can be delivered to the device under consideration. The factors going into this are **Wattage** needed, **Time** the device is on (whether that be nominal state, or other), and the **Voltage** required for use.




