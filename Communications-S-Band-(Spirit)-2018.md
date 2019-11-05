Problem Statement

The CubeSat project at Western University aims to help Western Engineering students gain valuable experience in the space domain, working alongside experts in the field including personnel from the Canadian Space Agency to develop a CubeSat. The Spirit Communication team is working to develop a system that uses S Band frequencies to allow communication between the CubeSat and the ground station. The main objective of the CubeSat is to send pictures and 360 immersive videos to the ground station.

Background Information

CubeSats are a class of research spacecrafts called nanosatellites [2]. The California Polytechnic State University and the Stanford University conceived a very low cost satellite project that became the CubeSat concept [1]. It was meant to be a project that could be built by a team of approximately 10 students in a couple of years. This concept has proven to be capable of carrying out missions for scientific research, Earth observation, meteorological measurements, and imaging [1].
 
CubeSat satellites are measured in units, denoted as U, that are 10cm x 10cm x 10cm where each unit weighs less than 1.4kg [1]. These satellites can be 1U, 2U, 3U or 6U. This concept is widely used by several institutions in over 40 countries [1].
 
Academic institutions, including universities, colleges, and even high schools, accounted for majority of CubeSat launches until 2013 [3]. With the improvement in the capability of microelectronics, CubeSats have gained popularity very rapidly among several industries [2]. They are now used in government agencies, research organizations and private companies. By 2014, most of the new CubeSats were for commercial or amateur projects [2].
 
Project Objectives

The communication subsystem’s main object is to transmit the data onboard Cubsat to the ground station. Using a 2-2.4GHz uplink and downlink, amateur radio bands will be used to control and receive data from the satellite. The CubeSat communication system is composed primarily of the telemetry and command systems, which send and receive data, respectively. Analog and digital data collected by the sensors and payload of the satellite must be relayed to the ground station via the telemetry system, which is composed of a transmitter that acts much like a “modem in a computer”.The transmitter then sends the signal to the ground station through the satellite’s antenna. A radio operating in the S-band at the ground station will receive the data signal and encode the stream to a form that may be interpreted by software on a laptop.

Methodology
Error Detection and Correction
Error correction ensure the reliability of delivered data over communication channels [4]. During transmission, noise is introduced into the signal, so it may corrupt the data and create error for the received signal. It is necessary to have some techniques of checking the received data to ensure the data is correctly reconstructed. The error detection and correction scheme can be done by adding redundancy to the data, such as checksum or repeated codes [4].
 
Forward Error Correcting (FEC) 
FEC is part of the encoding process where parity bits are added to the information bits to form the error-correcting codes (ECC). The decoder then uses ECC to correct the received data during information reconstruction. FEC is preferred in application which retransmissions are costly. It is suitable for satellite communication as the limited communication window to ground station can cause significant delay. However, the redundancy of codes also causes the data size to increase, so more data needs to be transmitted for the same information. 
 
Automatic Repeat Request(ARQ)
ARQ provides only error detection ability. The receiver requests a retransmission to the transmitter to resent the packet once it detects an error. It creates higher reliability since it requests new data rather than trying to correct the data. The disadvantage of ARQ is that it results a low transfer speed from retransmission delay.
 
 Source Coding
The primary task of a source coding is to represent a signal with the minimum number of (binary) symbols without exceeding an “acceptable level of distortion”, which is determined by the application.


Entropy Encoding
Entropy of a source is the measure of information. Basically, source codes try to reduce the redundancy present in the source and represent the source with fewer bits that carry more information. Data compression that explicitly tries to minimize the average length of messages according to a particular assumed probability model is called entropy encoding.
Various techniques used by source coding schemes try to achieve the limit of Entropy of the source. C(x) ≥ H(x), where H(x) is entropy of source (bit-rate), and C(x) is the bit-rate after compression. In particular, no source coding scheme can be better than the entropy of the source.

Channel Encoding:
Channel encoding is the process of changing a binary sequence (from source encoder) to an analog signal, in preparation for transmission. The digital modulator maps the binary sequences into signal waveforms that is then sent to the Modulator. channel encoding adds redundancy to the transmitted signal in order to detect errors during transmission. Appropriate error control coding must be employed to detect and remove errors from signal at receiving end.

Modulation:
A Modulator changes the signal from the digital modulator to the right frequency. It involves mixing an analog carrier wave with a baseband message signal to generate a modulated signal at a target S-band frequency. The goals of modulation are to match the source signal and available channel resources, transport the message signal through the channel with best possible reception quality, and occupy the least amount of spectral bandwidth. Amplitude, Phase, and frequency are the parameters that can be modified

Data Rate
The communications window restricts telemetry activities to many short bursts over the course of one day. Due to the short duration of availability, a high data rate is necessary. The maximum data size, together with the limited number of passes and variable pass length, will determine a minimum baud rate required for data transmission. Higher data rates are acceptable as long as they are reliable.

Low-Density Parity-Check Codes
LDPC codes are parity-check codes with the particular characteristic that the parity-check matrix is sparse. A regular LDPC code has the property that: every code digit is contained in the same number of equations, each equation contains the same number of code symbols. 

Decoding Complexity and Delay
Another important selection criterion for codes is the computational power required to use them at the required data rate. While encoding is, generally speaking, a simple task, decoding can be very complex. Spacecraft hardware has very limited computing power, due to electrical power and weight constraints, which is unfavourable for complex codes

Project Tasks and Responsibilities of the Team Members

Tasks of channel encoding/decoding:

         Two majority tasks on channel coding are: error correction and error detection. Error correction is the process of reconstructing the error-free data when errors detected in transmitted data. Error correction ensures that corrected and error-free messages are obtained on the receiver side. The specific task of error correction on channel coding part is implementing ARQ, FEC or a hybrid method that combines both ARQ and FEC functionality. 
         Error detection responses for checking occurrence of error data in received messages. Most commonly used methods realized in error detection are using a suitable hash function or a checksum algorithm. These processes add or calculate a fixed-length tag to a message which enables receivers to verify the delivered message by recomputing the tag and comparing it with the one provided. We plan to use parity bits, (CRC) checksum and Cryptographic hash functions to achieve the goal of error detection. The final goal is to test and select the best scheme or hybrid system to get maximum accuracy on message checking.

Tasks of source encoding/decoding:

Any available telecommunications medium has a limited capacity for data transmission. Since the bandwidth of a signal increases with the number of bits to be transmitted each second, an important function of a digital communications system is to represent the digitized signal by as few bits as possible—that is, to reduce redundancy. Redundancy reduction is accomplished by a source encoder, which often operates in conjunction with the analog-to-digital converter. The main task of the source coding part is implementing different Techniques for source encodings such as Huffman code, Lemple-Ziv code, Fano code and Shannon coed. In the result, an encoding method with the highest efficiency and the lowest bit rate requirement should be explored. 

To determine which coding method is most effective for the CubeSat application, each coding scheme will be evaluated to find the best fit for both uplink downlink. Simulation on both encoder and decoder will be performed for assessment. The evaluating factors to consider includes the decoding complexity, data rate, time delay, reliability, and power gain.
 
Tasks for Modulation:

The following must be considered when selecting a preliminary modulation scheme to test: Bit Error Rate (BER), Signal to Noise Ratio, and Spectral (Bandwidth) Efficiency. The key task is to select an appropriate modulation method that optimizes these considerations related to satellite design.
Frequency, Phase and Amplitude shift keying are commonly used modulation methods. Results from performance comparison rules out the most basic forms of modulation. Currently, Quadrature Phase shift Keying (QPSK) is a standard form of modulation in CubeSats for its low BER, good spectral efficiency [10], and proven low cost application [11]. QPSK is a good preliminary modulation method for its low BER, good spectral efficiency [10], and proven low cost application from [11]. Achieving QPSK Modulation through MATLAB simulation and Simulink modeling is a good building block for the first year of Western’s CubeSat Project.  Once QPSK modulation is achieved, other modulation schemes will be explored. One can continue with Offset QPSK to lower distortions in the envelope, ultimately maximizing spectral characteristics [10]. 

Future areas of interest are in Hybrid Modulation Schemes, as they can ensure better data rates through adaptive implementation in the worst link conditions [12]. Students can build upon phase shift keying that leads into more complex and more efficient Hybrid modulation, which is another good reason to start with a single modulation scheme. Hybrid Modulation also offers better energy efficiency as well as a better spectral efficiency in comparison with conventional [single scheme] modulation [12].

Preliminary Budget and Parts List/Software Tools

The CubeSat Project at Western is proposed to be three-year in length starting this year, it is currently at the very early stage of the mission. Within the one-year duration of capstone, the project will only be working on Phase A, constructing the preliminary design. It is unlikely that any physical hardware will be implemented in the capstone project because CubeSat components typically cost thousands. Most of the work done will be only computer simulations. 
 
MATLAB will be used to model CubeSat’s communication scheme, with the aid of the Communication Toolbox in Simulink. The software is available for free with a Western student account. In Simulink, the communication link can be modelled with block diagrams using various modulation, encoder and filter blocks. The link performance can be tested using BER and SNR graph and spectrum analyzer. 
 
In addition, it is prospected to use Arduino to implement a RF transceiver module. Having a physical prototype is useful to perform some real testing on transmitting and receiving data with the integration of using a microcontroller. The cost of Arduino, breadboard, and RF transceiver and microcontroller are approximately $50 in total, which can be all purchased online. 
