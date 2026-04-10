# PM

Aim

To implement and analyze phase modulation (PM) using Python's NumPy and Matplotlib libraries. Apparatus Required
1.	Software: Python with NumPy and Matplotlib libraries
2.	Hardware: Personal Computer Theory
Phase Modulation (PM) is a technique where the phase of the carrier wave is varied in proportion to the instantaneous amplitude of the input signal (message signal). Unlike frequency modulation, where the frequency is varied, in phase modulation, the phase angle of the carrier wave changes with the amplitude of the message signal.

The general form of a PM signal can be represented as:
<img width="606" height="341" alt="image" src="https://github.com/user-attachments/assets/f0d52c6f-5d9b-49c7-be47-74c319a04ef8" />

CODE
```
am = 5.7
fm = 210;        
ac = 10.7;      
fc = 2100;       
fs = 210000;      
b = 2.6;
b1 = 26;        
t = 0:1/fs:3/fm;
em = cos(2 * 3.14 * fm * t);
ec = ac * cos(2 * 3.14 * fc * t);
epm = ac * cos(2 * 3.14 * fc * t + b * sin(2 * 3.14 * fm * t));
epm1 = ac * cos(2 * 3.14 * fc * t + b1 * sin(2 * 3.14 * fm * t));
subplot(5,1,1);
plot(t, em);

subplot(5,1,2);
plot(t, ec);

subplot(5,1,3);
plot(t, efm);

epm = ac * cos(2 * 3.14 * fc * t + b * cos(2 * 3.14 * fm * t));
subplot(5,1,4);
plot(t, epm);

epm1 = ac * cos(2 * 3.14 * fc * t + b1 * cos(2 * 3.14 * fm * t));
subplot(5,1,5);
plot(t, epm);
```
Algorithm

1.	Initialize Parameters:

o	Set values for carrier amplitude (AcA_cAc), carrier frequency (fcf_cfc), message frequency (fmf_mfm), sampling frequency, and phase deviation sensitivity (kpk_pkp).
2.	Generate Time Axis:
o	Create a time vector for the signal duration based on the sampling frequency.
3.	Generate Message Signal:
o	Define the message signal as a cosine wave.
4.	Generate PM Signal:
o	Apply the PM modulation formula to obtain the modulated signal.
5.	Plot the Signals:
o	Use Matplotlib to plot the message signal, carrier signal, and phase-modulated signal.

Output Waveform :

<img width="1897" height="1113" alt="image" src="https://github.com/user-attachments/assets/a8a74aac-7fc9-4881-afbf-c505b6a38c49" />

 
Result

The message signal, carrier signal, and phase-modulated (PM) signal will be displayed in separate plots. The modulated signal will show phase variations corresponding to the amplitude of the message signal.












