# Block Diagram

<p align = "center">
<img
src = "https://user-images.githubusercontent.com/74801436/172669065-1eff016f-9713-41fc-b002-03742fc4a3c4.jpg"
>
</p>

# Links To Parts 
* [Transceiver](https://github.com/cubesat-project/CubeSat/tree/master/Ground%20Segment/COMMS%20--%20GS%202019/Link%20Budget/Equipment/SDR%20Transceiver%20Grounstation%20prelim%20Nick)
* [LEO Antenna](https://www.m2inc.com/FG436CP16) 
* [Polarity Switch](https://www.m2inc.com/FGPS70CM)
* [Surge Protector](https://www.polyphaser.com/type-n-surge-protector-6ghz-4ghz-gas-discharge-tube-gt-nff-al)
* [Cavity Bandpass](https://www.etlsystems.com/sites/default/files/products/downloads/714008%20v1.1.pdf)
* [Coaxial LNA](https://www.mouser.ca/ProductDetail/Mini-Circuits/ZFL-1000LN%2b?qs=Wj%2FVkw3K%252BMBJzklLmh07%252BA%3D%3D)
* [Bandpass Filter](https://www.digikey.ca/en/products/detail/taoglas-limited/DBP-433-T-A-30/9972850)
* [Wide-Band Limiter](https://www.minicircuits.com/WebStore/dashboard.html?model=ZFLM-43-5W%2B)
* [Coax Cable](https://www.digikey.ca/en/products/detail/amphenol-times-microwave-systems/LMR-400/9644064)
* Wide-Band Power Amplifier
  * In selection process
* Coaxial Circulator
* Dual Junction Circulator

# Responsibilities
## Orbit Tracking System
* Developing a predictive model for determining the location of the satellite in space given telemetric information 
* Correcting for pointing error to ensure maximum uplink during 
* Designing algorithms to determine pointing angles given geological location and elevation

## Angular Position System
* Position the antennae to point in the direction of the satellite to enable data transfer
* Implementing feedback loop using rotary sensors to get exact angular position
* Ensuring selected actuators can function in varying environments under the loads exerted by the equipment

## Pointing Control System
* Implementing a safety feature should the cubesat "go dark"
* Controlling actuators to move to their required positions in an acceptable amount time

