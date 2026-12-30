# EXPT-3-SSB-SC-AM-MODULATOR-AND-DEMODULATOR
Simulation of SSB-SC AM modulator and demodulator using SCILAB. Demonstrates the generation of a Single Sideband Suppressed Carrier signal by selecting one sideband and recovering the original message signal using coherent detection. Includes signal generation, modulation, demodulation and waveform analysis.
# AIM: 
SSB-SC-AM MODULATOR AND DEMODULATOR  
To write a program to perform SSBSC modulation and demodulation using 
SCI LAB and study its spectral characteristics 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB  
Note: Keep all the switch faults in off position 
# Algorithm 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the message signal. 
 Amplitude: Maximum amplitude of the message signal. 
2. Generate Signals: 
 Message Signal: The baseband signal that will be modulated. 
 Carrier Signal: A high-frequency signal used for modulation. 
 Analytic Signal: Constructed using the Hilbert transform to get the in-phase and 
quadrature components. 
3. SSBSC Modulation: 
 Modulated Signal: Create the SSBSC signal using the in-phase and quadrature 
components, modulated by the carrier. 
4. SSBSC Demodulation: 
 Mixing: Multiply the SSBSC signal with the carrier to retrieve the message signal. 
 Low-pass Filtering: Apply a low-pass filter to remove high-frequency components 
and recover the original message signal. 
5. Visualization: 
Plot the message signal, carrier signal, SSBSC modulated signal, and the recovered signal after 
demodulation. 
# PROCEDURE 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
 Verify the generated waveform using Tabulation and Model Waveform 
# TABULATION 
<img width="1600" height="709" alt="WhatsApp Image 2026-12-30 at 6 52 50 PM" src="https://github.com/user-attachments/assets/81811446-effb-4eb6-9d21-70528b0d1c82" />


# CALCULATION 
<img width="661" height="1600" alt="image" src="https://github.com/user-attachments/assets/ca6767b6-5240-4f0b-a031-d4911ab4e30d" />
<img width="1446" height="1599" alt="image" src="https://github.com/user-attachments/assets/4ecf231e-8b6c-498e-b276-46797859c0fa" />


# MODEL GRAPH 
<img width="1447" height="823" alt="WhatsApp Image 2026-12-30 at 6 54 42 PM" src="https://github.com/user-attachments/assets/153a13dc-da2f-4542-b16b-b48de6015341" />


# RESULT
<img width="1471" height="837" alt="image" src="https://github.com/user-attachments/assets/d261e473-83c5-4fd6-a4a4-69242c26483a" />
