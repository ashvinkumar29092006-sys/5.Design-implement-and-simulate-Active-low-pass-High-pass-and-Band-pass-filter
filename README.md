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
  **CIRCUIT DIAGRAM**


<img width="400" height="307" alt="image" src="https://github.com/user-attachments/assets/66c96c58-980c-4b53-a3de-e7ca69bb1b70" />


  **MODEL GRAPH:**

  <img width="448" height="310" alt="image" src="https://github.com/user-attachments/assets/0855cf64-d9de-4f8a-9137-4b4fb5977dac" />



  **TABULATION:**


 <img width="485" height="478" alt="image" src="https://github.com/user-attachments/assets/b44f04f7-b500-4a46-97ce-9726adda8474" />

**graph**


<img width="453" height="597" alt="image" src="https://github.com/user-attachments/assets/cf60b29d-9753-4968-998b-c9694e77d032" />



**HPF:**
  **CIRCUIT DIAGRAM**


<img width="361" height="240" alt="image" src="https://github.com/user-attachments/assets/acec703d-b900-4f73-9dc1-2256b9554c2e" />

  


  **MODEL GRAPH:**


<img width="385" height="282" alt="image" src="https://github.com/user-attachments/assets/a3caa223-d28b-4bc8-914a-e63ceeea07ba" />


  **TABULATION:**


  <img width="588" height="622" alt="image" src="https://github.com/user-attachments/assets/fe5a197b-8ca8-4a71-a26f-16a2cf4eaab2" />


**graph** 


<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/9e357288-ad80-4ee0-a8da-d1e261da2b7d" />



  **BPF:**
  **CIRCUIT DIAGRAM**

  

<img width="398" height="242" alt="image" src="https://github.com/user-attachments/assets/6af08de8-e767-4918-8608-f7555b9ab028" />



  **MODEL GRAPH:**

  

<img width="408" height="382" alt="image" src="https://github.com/user-attachments/assets/fc83eade-5caf-4fea-bece-b700a7822e6b" />

  **TABULATION:**


  <img width="435" height="487" alt="image" src="https://github.com/user-attachments/assets/c0197cc7-1514-4100-97f5-ea3a368e7dfa" />


**graph**


<img width="485" height="561" alt="image" src="https://github.com/user-attachments/assets/fdc3bdc4-29cd-48af-aaab-cf8fa3d0e714" />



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


  <img width="1600" height="821" alt="image" src="https://github.com/user-attachments/assets/6e4ca507-8127-4c7d-9376-7661ecf344f3" />
\

  <img width="1600" height="823" alt="image" src="https://github.com/user-attachments/assets/a921cba0-5d89-4ef2-af06-4450f90a247d" />



<img width="1600" height="848" alt="image" src="https://github.com/user-attachments/assets/05860bb0-542a-45ce-9d1b-cdf6021c4d13" />


**RESULT:**
Thus the Active Low pass, High pass and Band Pass Filters are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
 
