# Background Information

The communications team is developing a communications system that will establish and maintain the link between a newly built ground station and the CubeSat in space, with the purpose of raising awareness and excitement for amateur radio. The new ground station will enable CubeSat team members, as well as other Western University students and outreach partners, to study and practice amateur radio outside the classroom. This communication system will operate in the Ultra High Frequency (UHF) range, which is 300MHz - 3GHz. Specifically, we are pursuing the 435-438MHz amateur satellite band.

# Link Budget
## Document Link 
[Link Budget](https://github.com/cubesat-project/CubeSat/blob/5ab15e470560d12cee8d3e635b73f6cd79e15fbb/Ground%20Segment/COMMS%20--%20GS%202022/Link%20Budget/UHF-LinkBudget-Western%20(1).xlsx)

Work on the Link Budget is regularly updated on a different platform, however the most up-to-date version (06-06-2022) is linked. 

## Power Management
### Uplink Budget
<table>
  <tr>
    <th colspan="3">Uplink Budget</th>
  </tr>
  <tr>
    <th colspan="3">Ground Station Power Output</th>
  </tr>
  <tr>
    <td>Transmitter power output</td>
    <td>1.00</td>
    <td>W</td>
  </tr>
  <tr>
    <td></td>
    <td>0.00</td>
    <td>dBW</td>
  </tr>
  <tr>
    <td></td>
    <td>30.00</td>
    <td>dBm</td>
  </tr>
  <tr>
    <td>Antenna Gain</td>
    <td>13.3</td>
    <td>dBi</td>
  </tr>
  <tr>
    <td>Effective isotropic radiated power (EIRP)</td>
    <td>12.52</td>
    <td>dBW</td>
  </tr>
  <tr>
    <th colspan="3">Uplink Path Losses</th>
  </tr>
  <tr>
    <td>Path losses</td>
    <td>150.50</td>
    <td>dB</td>
  </tr>
  <tr>
    <td>Atmospheric losses</td>
    <td>1.862453476</td>
    <td>dB</td>
  </tr>
  <tr>
    <td>Isotropic signal level at satellite</td>
    <td>-140.87</td>
    <td>dBW</td>
  </tr>
  <tr>
    <th colspan="3">Satellite (SNR Method)</th>
  </tr>
  <tr>
    <td>Satellite antenna gain</td>
    <td>1.5</td>
    <td>dBi</td>
  </tr>
  <tr>
    <td>Satellite effective noise temperature</td>
    <td>332.62</td>
    <td>K</td>
  </tr>
  <tr>
    <td>Satellite figure of merrit (G/T)</td>
    <td>-24.12</td>
    <td>dB/K</td>
  </tr>
  <tr>
    <td>Satellite Receiver Bandwidth</td>
    <td>25</td>
    <td>KHz</td>
  </tr>
  <tr>
    <td>Signal-to-Noise Power Ratio at G.S. Rcvr:</td>
    <td>19.33</td>
    <td>dB</td>
  </tr>
  <tr>
    <td>Digital System Required S/N:</td>
    <td>13.90</td>
    <td>dB</td>
  </tr>
  <tr>
    <td>System Link Margin</td>
    <td>5.43</td>
    <td>dB</td>
  </tr>
  <tr>
    <th colspan="3">Satellite (Eb/No Method)</th>
  </tr>
  <tr>
    <td>Satellite antenna gain</td>
    <td>1.5</td>
    <td>dBi</td>
  </tr>
  <tr>
    <td>Satellite effective noise temperature</td>
    <td>332.62</td>
    <td>K</td>
  </tr>
  <tr>
    <td>Satellite figure of merit (G/T)</td>
    <td>-23.92</td>
    <td>dB/K</td>
  </tr>
  <tr>
    <td>System allowed BER</td>
    <td>1.00E-05</td>
    <td></td>
  </tr>
  <tr>
    <td>Eb/No threshold</td>
    <td>13.90</td>
    <td>dB</td>
  </tr>
  <tr>
    <td>System link margin</td>
    <td>9.79</td>
    <td>dB</td>
  </tr>
  <tr>
    <th colspan="3">Data Rates</th>
  </tr>
  <tr>
    <td>Actual data rate</td>
    <td>9600</td>
    <td>bps</td>
  </tr>
</table>

### Downlink Budget
<table>
  <tr>
    <th colspan="3">Downlink Budget</th>
  </tr>
  <tr>
    <th colspan="3">Satellite Power Output </th>
  </tr>
  <tr>
    <td>Transmitter power output</td>
    <td>1.00</td>
    <td>W</td>
  </tr>
  <tr>
    <td></td>
    <td>0.00</td>
    <td>dBW</td>
  </tr>
  <tr>
    <td></td>
    <td>30.00</td>
    <td>dBm</td>
  </tr>
  <tr>
    <td>Sat. antenna Gain</td>
    <td>1.5</td>
    <td>dBi</td>
  </tr>
  <tr>
    <td>Effective isotropic radiated power (EIRP)</td>
    <td>1.05</td>
    <td>dBW</td>
  </tr>
  <tr>
    <th colspan="3">Downlink Path</th>
  </tr>
  <tr>
    <td>Free-Space Path losses</td>
    <td>150.50</td>
    <td>dB</td>
  </tr>
  <tr>
    <td>Atmospheric losses</td>
    <td>1.862453476</td>
    <td>dB</td>
  </tr>
  <tr>
    <td>Ionospheric Losses</td>
    <td>0.5</td>
    <td>dB</td>
  </tr>
  <tr>
    <td>Isotropic signal level at GS</td>
    <td>-152.34</td>
    <td>dBW</td>
  </tr>
  <tr>
    <th colspan="3">Ground Station (SNR Method)</th>
  </tr>
  <tr>
    <td>GS antenna gain</td>
    <td>13.30</td>
    <td>dBi</td>
  </tr>
  <tr>
    <td>GS receiver bandwidth</td>
    <td>25</td>
    <td>KHz</td>
  </tr>
  <tr>
    <td>Received noise power at GS</td>
    <td>-127.77</td>
    <td>dBm</td>
  </tr>
  <tr>
    <td>Actual signal-to-noise ratio</td>
    <td>16.68</td>
    <td>dB</td>
  </tr>
  <tr>
    <td>Required signal-to-noise ratio</td>
    <td>13.15</td>
    <td>dB</td>
  </tr>
  <tr>
    <td>System link margin</td>
    <td>3.53</td>
    <td>dB</td>
  </tr>
  <tr>
    <th colspan="3">Ground Station (Eb/No Method)</th>
  </tr>
  <tr>
    <td>GS antenna gain</td>
    <td>13.3</td>
    <td>dBi</td>
  </tr>
  <tr>
    <td>GS effective noise temperature</td>
    <td>490.25</td>
    <td>K</td>
  </tr>
  <tr>
    <td>GS figure of merit (G/T)</td>
    <td>-14.45</td>
    <td>dB/K</td>
  </tr>
  <tr>
    <td>System allowed BER</td>
    <td>1.00E-05</td>
    <td></td>
  </tr>
  <tr>
    <td>Eb/No threshold</td>
    <td>13.15</td>
    <td>dB</td>
  </tr>
  <tr>
    <td>System link margin</td>
    <td>8.67/td>
    <td>dB</td>
  </tr>
  <tr>
    <th colspan="3">Data Rates</th>
  </tr>
  <tr>
    <td>Actual data rate</td>
    <td>9600</td>
    <td>bps</td>
  </tr>
</table>

# Equipment
## Antenna
### Specs:
* Frequency range = 435MHz +- 5MHz
* LHCP Forwards, RHCP Backwards
* Peak Gain = 1.6 dBi 
* Input Impedance = 50 ohms
* Weight = 30 g

## Antenna Simulation: 
### Iteration 1



<table>
  <tr>
    <th>Monopole Offset (Degrees)</th>
    <th>Maximum Gain (dB)</th>
  </tr>
  <tr>
    <td>0</td>
    <td>3.9</td>
  </tr>
  <tr>
    <td>10</td>
    <td>3.37</td>
  </tr>
  <tr>
    <td>20</td>
    <td>3.23</td>
  </tr>
  <tr>
    <td>30</td>
    <td>3.07</td>
  </tr>
  <tr>
    <td>40</td>
    <td>2.89</td>
  </tr>
  <tr>
    <td>45</td>
    <td>2.2</td>
  </tr>
  <tr>
    <td>50</td>
    <td>2.15</td>
  </tr>
  <tr>
    <td>60</td>
    <td>1.69</td>
  </tr>
  <tr>
    <td>70</td>
    <td>1.28</td>
  </tr>
  <tr>
    <td>80</td>
    <td>0.74</td>
  </tr>
  <tr>
    <td>90</td>
    <td>0.23</td>
  </tr>
</table>

<img src = "https://github.com/cubesat-project/CubeSat/blob/master/Ground%20Segment/COMMS%20--%20GS%202022/Antenna%20Simulations/Iteration%201/Monopole_10deg.png" width = "550" height = "450">
<br/>
<img src = "https://github.com/cubesat-project/CubeSat/blob/master/Ground%20Segment/COMMS%20--%20GS%202022/Antenna%20Simulations/Iteration%201/Monopole_45deg.png"  width = "450" height = "350">

<br/>

### Iteration 2
Refer [here](https://github.com/cubesat-project/CubeSat/blob/master/Ground%20Segment/COMMS%20--%20GS%202022/Antenna%20Simulations/Ansys%20Ukpik-1%20Report.docx) for more information between Iteration 2 vs Iteration 1.




Nominal Antenna Deployment State:
* Angle = 45 degrees


<table>
  <tr>
    <th>Monopole Offset (Degrees)</th>
    <th>Maximum Gain (dB)</th>
  </tr>
  <tr>
    <td>45</td>
    <td>1.2</td>
</tr>
<table>


![Iteration 2 - frame](https://github.com/cubesat-project/CubeSat/blob/master/Ground%20Segment/COMMS%20--%20GS%202022/Antenna%20Simulations/AnsysCubeSatFrame.png)

![Rad 1](https://github.com/cubesat-project/CubeSat/blob/5ab15e470560d12cee8d3e635b73f6cd79e15fbb/Ground%20Segment/COMMS%20--%20GS%202022/Antenna%20Simulations/AnsysTotalGain.png)

![Rad 2](https://github.com/cubesat-project/CubeSat/blob/5ab15e470560d12cee8d3e635b73f6cd79e15fbb/Ground%20Segment/COMMS%20--%20GS%202022/Antenna%20Simulations/AnsysTotalGain_withFrame.png)

![Azumith Pattern](https://github.com/cubesat-project/CubeSat/blob/master/Ground%20Segment/COMMS%20--%20GS%202022/Antenna%20Simulations/Azumith%20pattern.PNG)

![Elevation Pattern](https://github.com/cubesat-project/CubeSat/blob/master/Ground%20Segment/COMMS%20--%20GS%202022/Antenna%20Simulations/Elevation%20pattern.PNG)

### Other Information
[Link to Antenna ](https://gomspace.com/shop/subsystems/communication-systems/nanocom-ant430.aspx)

## Transceiver
### Specs
* Frequency Range: 430 - 440 MHz
* GMSK and FSK modulation 
* Noise Figure: 1.5dB
* Data Rate capabilities: 1.2kbps - 19.2 kbps 
* Half Duplex
* Output Power: 1W 
* Weight = 90g
 

### Other
[Link to Transceiver](https://www.endurosat.com/products/cubesat-uhf-transceiver-type-ii/)
