# EXPT-1-GENERATION-AND-DETECTION-OF-AM-USING-SCILAB
Generation and detection of Amplitude Modulation (AM) using SCILAB. This experiment demonstrates the generation of AM signals by varying the carrier amplitude according to the message signal and the recovery of the original message signal using envelope detection. Includes simulation and waveform analysis.
# AIM: 
To generate and detect the amplitude modulation and demodulation using 
SCILAB and to calculate modulation index of AM. 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB 
# THEORY: 
Modulation can be defined as the process by which the characteristics of carrier 
wave are varied in accordance with the modulating wave (signal). Modulation is 
performed in a transmitter by a circuit called a modulator. 
Need for modulation is as follows: 
 Avoid mixing of signals 
 Reduction in antenna height 
 long distance communication 
 Multiplexing 
 Improve the quality of reception 
 Ease of radiation. 
Amplitude Modulation is the process of changing the amplitude of a relatively high 
frequency carrier signal in proportion with the instantaneous value of the modulating 
signal. The output waveform contains all the frequencies that make up the AM signal and 
is used to transport the information through the system. Therefore the shape of the 
modulated wave is called the AM envelope. With no modulating signal the output 
waveform is simply the carrier signal. Coefficient of modulation is a term used to 
describe the amount of amplitude change present in an AM waveform. There are three 
degrees of modulation available based on value of modulation index. 
1) Under modulation : m<1, Em < Ec 
2) Critical modulation: m-1, Em = Ec 
3) Over modulation: m>1, Em > Ec 
Note: Keep all the switch faults in off position 
# Algorithm  
1. Define Parameters 
First, define the parameters for your signals: 
 Carrier frequency (fc) 
 Modulating signal frequency (fm) 
 Sampling frequency (Fs) 
 Duration of the signal (T) 
2.Create a time vector based on the sampling frequency and duration. 
3. Create Modulating Signal 
Define the modulating signal (message signal). 
4. Create Carrier Signal 
Define the carrier signal. 
5. Perform Amplitude Modulation 
Multiply the carrier signal by the modulating signal plus 1 (to ensure the modulation 
depth). 
6. Plot the Signals 
Visualize the modulating, carrier, and modulated signals. 
7. Demodulate the AM Signal 
To demodulate, you can use envelope detection. One way is to rectify the signal and then 
apply a low-pass filter.  
8. Plot the Demodulated Signal 
Visualize the demodulated signal. 
9. Compare Signals 
Compare the original modulating signal with the demodulated signal. 
PROCEDURE 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
# TABULATION
<img width="1280" height="829" alt="image" src="https://github.com/user-attachments/assets/d2bb29de-2952-461b-b8f5-07def70c9a7c" />

# CALCULATION
<img width="1280" height="1094" alt="image" src="https://github.com/user-attachments/assets/f10fc7fb-793d-40de-adee-5027fbefb9c8" />
<img width="1280" height="411" alt="image" src="https://github.com/user-attachments/assets/0b7c81d1-116c-4e8d-b54a-879273353cf0" />


# MODEL GRAPH 
<img width="975" height="1280" alt="image" src="https://github.com/user-attachments/assets/d5e3515e-f902-45c2-98d2-b3156b2b5dec" />
<img width="1280" height="697" alt="image" src="https://github.com/user-attachments/assets/d1a58a04-3fbf-4584-8fd8-a1641e78f663" />


# RESULT
<img width="1280" height="693" alt="image" src="https://github.com/user-attachments/assets/d65e1700-2d0d-4bbd-86e4-3a0080795e32" />




