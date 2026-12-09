# 5.Design-implement-and-simulate-Active-low-pass-High-pass-and-Band-pass-filter

**AIM:**
To design and obtain the frequency response of i)	First order Low Pass Filter (LPF) ii)	First order High Pass Filter (HPF) iii)	Band pass filter and also simulate it using LT-Spice.

**APPARATUS  and SOFTWARE REQUIRED:**
S.No	Name of the Apparatus	Range
1.	Function Generator	3 MHz
2.	DSO	30 MHz
3.	Dual RPS	(0 – 30) V
4.	Op-Amp	µA741
5.	Bread Board	
6.	Resistors	1.6K,10K,5.86K,38.8K,7.9K
7.	Connecting wires and probes	As required
8.  LT SPICE software

**THEORY:**

**LOW PASS FILTER**

A LPF allows frequencies from 0 to higher cut of frequency, fH. At fH the gain is 0.707 Amax, and after fH gain decreases at a constant rate with an increase in frequency. The gain decreases 20dB each time the frequency is increased by 10. Hence the rate at which the gain rolls off after fH is 20dB/decade or 6 dB/ octave, where octave signifies a two fold increase in frequency. The frequency f=fH is called the cut off frequency because the gain of the filter at this frequency is down by 3 dB from 0 Hz. Other equivalent terms for cut-off frequency are -3dB frequency, break frequency, or corner frequency.
 
**HIGH PASS FILTER**

The frequency at which the magnitude of the gain is 0.707 times the maximum value of gain is called low cut off frequency. Obviously, all frequencies higher than fL are pass band frequencies with the highest frequency determined by the closed –loop band width all of the op-amp.

**BAND PASS FILTER**

A band pass filter has a pass band between two cutoff frequencies fH and fL such that fH > fL. Any input frequency outside this pass band is attenuated. There are two types of band-pass filters. Wide band pass and Narrow band pass filters. We can define a filter as wide band pass if its quality factor Q <10. If Q>10, then we call the filter a narrow band pass filter. A wide band pass filter can be formed by simply cascading high-pass and low-pass sections. The order of band pass filter depends on the order of high pass and low pass sections.

**DESIGN:LPF & HPF**

Given: fH = 1 KHz = 1/ (2πRC)
Let C = 0.1 µF, R = 1.6 KΩ
For n = 2, α (damping factor) = 1.414, Passband gain = Ao = 3 - α =3 – 1.414 = 1.586.
Transfer function of second order butterworth LPF as:
H(s) = 1.586/S2 + 1.414 s + 1
Now	Ao = 1 + (Rf / R1) = 1.586 = 1 + 0.586
Let Ri = 10 KΩ, then Rf = 5.86 KΩ

**DESIGN: BAND PASS FILTER**

Design a BPF to pass a band of 400Hz to 2KHz with a pass band gain of 4.
1.	Select the highest cut-off frequency of LPF as fH = 10 KHz and the lowest cut-off frequency of HPF as fL = 1 KHz.
2.	Design the HPF first by taking fL = 1KHz. Assume the value of C < 1μf.
3.	 Let C = 0.1μf.
4.	Calculate R from the expression. Given: fH = 2KHz = 1/ (2πR1C1)
5.	Let C1 = 0.1 µF, R1 = 7.9 KΩ
Given: fL = 400Hz = 1/ (2πR2C2)
Let C2 = 0.1 µF, R2 = 39.8 KΩ
Pass band Gain=4
Now		Ao = 1 + (Rf / R1) 2-1=(Rf / Ri)
Ri = Rf
Let Ri = Rf = 10 KΩ


**PROCEDURE - (LPF & HPF):**

1.	Connect the circuit as shown in the circuit diagram.
2.	Select the corresponding cut-off frequency (higher or lower) and determine the value of C&R. select the value of R1 & Rf depending on desired passband gain Af..
3.	Apply a constant voltage input sinusoidal signal to the non-inverting terminal of op-amp.
4.	Tabulate the output voltage Vo with respect to different values of input frequency.
5.	Calculate passband gain and plot the graph of frequency versus voltage gain & check the graph to get approximately the same characteristic as shown in the model graph.
 
**BAND PASS FILTER**

1.	Select the lower and higher cut-off frequency and calculate the value of R & C for the given frequencies.
2.	Design for LPF & HPF separately and then combine the circuit by first placing the HPF followed by a LPF (i.e) HPF in series with LPF.
3.	Connect the circuit as shown in the circuit diagram.
4.	Apply a constant voltage input sinusoidal signal to the non-inverting terminal of op-amp.
5.	Tabulate the output voltage Vo with respect to different values of input frequency.
6.	Calculate passband gain and plot the graph of frequency versus voltage gain & check the graph to get approximately the same characteristic as shown in the model graph.
 

**LPF:**
  **CIRCUIT DIAGRAM **MODEL GRAPH, **TABULATION:******
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/68a0c809-e617-42a1-9e72-64d817e145f6" />

**graph**
<img width="1536" height="1281" alt="image" src="https://github.com/user-attachments/assets/25fa0e3c-d93f-4d4a-a351-f1a7c02e103d" />



 


**HPF:**
  **CIRCUIT DIAGRAM, MODEL GRAPH ,TABULATION:**
  <img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/33e2279c-ed8d-413e-b45b-511a574a5616" />
  <img width="1536" height="1126" alt="image" src="https://github.com/user-attachments/assets/4e24d5cb-87ac-4d0c-9413-3e713c0e9c4f" />

**grph**
<img width="1536" height="1210" alt="image" src="https://github.com/user-attachments/assets/c3b2aac1-5412-48f3-b3fb-690e1eef05f8" />



  **BPF:**
  **CIRCUIT DIAGRAM,MODEL GRAPH ,TABULATION:**
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/9270b479-59a2-460c-bdb7-4406cd805683" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/590d555f-81dd-4a75-bc65-2d0804351f81" />
**graph**
<img width="1536" height="1206" alt="image" src="https://github.com/user-attachments/assets/ea59a21b-fe00-4bdf-b6c7-6ae621ad6cf6" />




**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
•	New schematic window open.
•	Pick and paste the required component from the library and draw the circuit diagram .
•	Complete the connection.
•	Save the file by giving file name.
•	Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•	Click on the run option ->simulation window opens->place the probe ->output graph is obtained.
 
  **LT SPICE**
  **CIRCUIT and Waveform**
  <img width="985" height="1280" alt="image" src="https://github.com/user-attachments/assets/5adcf226-4d04-4ef1-ae24-80433b79718f" />
   <img width="976" height="1280" alt="image" src="https://github.com/user-attachments/assets/2c5773e3-d396-4afe-8950-b46a93360e5c" />
<img width="992" height="1280" alt="image" src="https://github.com/user-attachments/assets/45f30b1b-bb1c-4604-9c41-2272d7e4b051" />
<img width="968" height="1280" alt="image" src="https://github.com/user-attachments/assets/62996303-251c-4196-8e18-ed80a5614073" />
<img width="971" height="1280" alt="image" src="https://github.com/user-attachments/assets/29f2cd70-d952-4a19-b780-c2d74c1e9f9e" />
<img width="988" height="1280" alt="image" src="https://github.com/user-attachments/assets/7ea8f523-3e53-444e-81c0-c1f2c812d0ca" />

  

**RESULT:**
Thus the Active Low pass, High pass and Band Pass Filters are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
 
