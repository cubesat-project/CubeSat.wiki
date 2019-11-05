# Background Information
The goal of the CubeSat project is for Western Engineering students to gain experience in the space domain, working alongside the Nunavut Arctic College and the Canadian Space Agency to develop a CubeSat. As part of the communications team, we are developing the communications system for a nanosatellite (CubeSat), located in Earth’s orbit. This communication system will operate in the Ultra High Frequency (UHF) range, which is 300MHz - 3GHz. The main objective of the CubeSat transmitter is to send pictures, 360° immersive video, and health monitoring data to a ground station on Earth. The main objective of the CubeSat receiver is to receive commands from the groundstation. 

# Link Budget
## Document Link 
[Link Budget](https://github.com/cubesat-project/CubeSat/blob/master/Ground%20Segment/COMMS%20--%20GS%202019/Link%20Budget/UHF-LinkBudget-Western.xlsx)

Work on the Link Budget is currently being maintained in the Grounstation Segment in 2019/220.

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
    <td>12.90</td>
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
    <td>-140.49</td>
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
    <td>19.71</td>
    <td>dB</td>
  </tr>
  <tr>
    <td>Digital System Required S/N:</td>
    <td>13.90</td>
    <td>dB</td>
  </tr>
  <tr>
    <td>System Link Margin</td>
    <td>5.81</td>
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
    <td>10.17</td>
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
    <td>1.11</td>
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
    <td>-152.28</td>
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
    <td>16.74</td>
    <td>dB</td>
  </tr>
  <tr>
    <td>Required signal-to-noise ratio</td>
    <td>13.15</td>
    <td>dB</td>
  </tr>
  <tr>
    <td>System link margin</td>
    <td>3.59</td>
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
    <td>8.72</td>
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

# Communication Protocol 
## AX.25 
* Modulo 8
* 7 frames of information before an acknowledge is required 
* Information per packet: 776 bits (84.35%) 
* Overhead: 144 bits (15.65%) 
* Network Protocol --> not implemented 

## Frame Structure
![Packet Structure](https://d3jh33bzyw1wep.cloudfront.net/s3/W1siZiIsIjIwMTkvMDEvMjQvMTUvMTAvMTQvODgzL2NvZGUxLlBORyJdXQ)

n = 97 for Endurosat Transceiver

## Transmit / Receive Diagrams 
### Video Aquisition 


### Firmware update 

# Equipment
[Antenna](https://gomspace.com/shop/subsystems/communication-systems/nanocom-ant430.aspx)

![CubeSat Antenna GOMspace](https://gomspace.com/Storage/cache/img/Storage/plugin_files/shop/productimages/21/d5b936bdd0cba85e980bf91fae405afd.png)

[Transceiver](https://www.endurosat.com/products/cubesat-uhf-transceiver-type-ii/)

![CubeSat Transceiver Endurosat](https://www.endurosat.com/wp-content/uploads/2017/04/cubesat-UHF-Transceiver-II-endurosat-2-700x467.jpg)