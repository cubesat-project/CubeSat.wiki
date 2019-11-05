# Background Information
The goal of the CubeSat project is for Western Engineering students to gain experience in the space domain, working alongside the Nunavut Arctic College and the Canadian Space Agency to develop a CubeSat. As part of the communications team, we are developing the communications system for a nanosatellite (CubeSat), located in Earth’s orbit. This communication system will operate in the Ultra High Frequency (UHF) range, which is 300MHz - 3GHz. The main objective of the CubeSat transmitter is to send pictures, 360° immersive video, and health monitoring data to a ground station on Earth. The main objective of the CubeSat receiver is to receive commands from the groundstation. 

# Link Budget
## Document Link 
[Link Budget](https://github.com/cubesat-project/CubeSat/blob/master/Ground%20Segment/COMMS%20--%20GS%202019/Link%20Budget/UHF-LinkBudget-Western.xlsx)

Work on the Link Budget is currently being maintained in the Grounstation Segment in 2019/220.

## Power Management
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
    <td>Total transmission line losses</td>
    <td>0.40</td>
    <td>dB</td>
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
    <td>GS antenna pointing losses</td>
    <td>0.30</td>
    <td>dB</td>
  </tr>
  <tr>
    <td>GS-to-Sat. antenna polarization losses</td>
    <td>0.23</td>
    <td>dB</td>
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
    <td>Ionospheric Losses</td>
    <td>0.5</td>
    <td>dB</td>
  </tr>
  <tr>
    <td>Rain Losses</td>
    <td>0.00</td>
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
    <td>Satellite antenna pointing loss</td>
    <td>0.30</td>
    <td>dB</td>
  </tr>
  <tr>
    <td>Satellite antenna gain</td>
    <td>1.5</td>
    <td>dBi</td>
  </tr>
  <tr>
    <td>Satellite total T.L losses</td>
    <td>0.4</td>
    <td>dB</td>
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
    <td>Signal Power at satellite LNA Input</td>
    <td>-139.69</td>
    <td>dBW</td>
  </tr>
  <tr>
    <td>Satellite Receiver Bandwidth</td>
    <td>25000</td>
    <td>Hz</td>
  </tr>
  <tr>
    <td>Satellite Receiver Noise Power</td>
    <td>-159.40</td>
    <td>dBW</td>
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
    <td>Satellite antenna pointing loss</td>
    <td>0.30</td>
    <td>dB</td>
  </tr>
  <tr>
    <td>Satellite antenna gain</td>
    <td>1.5</td>
    <td>dBi</td>
  </tr>
  <tr>
    <td>Satellite total transmission line loss</td>
    <td>0.20</td>
    <td>dB</td>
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
    <td>Satellite signal-to-noise power density (S/No)</td>
    <td>63.89</td>
    <td>dBHz</td>
  </tr>
  <tr>
    <td>System desired data rate</td>
    <td>9600</td>
    <td>bps</td>
  </tr>
  <tr>
    <td></td>
    <td>39.82</td>
    <td>dBHz</td>
  </tr>
  <tr>
    <td>Telemetry system Eb/No for the downlink</td>
    <td>24.07</td>
    <td>dB</td>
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
    <td>Theoretical channel capacity</td>
    <td>87025.90</td>
    <td>bps</td>
  </tr>
  <tr>
    <td>Actual data rate</td>
    <td>9600</td>
    <td>bps</td>
  </tr>
</table>

# Equipment
[Antenna](https://gomspace.com/shop/subsystems/communication-systems/nanocom-ant430.aspx)

![CubeSat Antenna GOMspace](https://gomspace.com/Storage/cache/img/Storage/plugin_files/shop/productimages/21/d5b936bdd0cba85e980bf91fae405afd.png)

[Transceiver](https://www.endurosat.com/products/cubesat-uhf-transceiver-type-ii/)

![CubeSat Transceiver Endurosat](https://www.endurosat.com/wp-content/uploads/2017/04/cubesat-UHF-Transceiver-II-endurosat-2-700x467.jpg)