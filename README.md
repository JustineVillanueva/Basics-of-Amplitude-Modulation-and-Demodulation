# Basics-of-Amplitude-Modulation-and-Demodulation
### Objective
The objective of this repository is to demonstrate practical competence in analog communication systems through a structured set of laboratory experiments. These experiments cover oscilloscope configuration and signal analysis, amplitude modulation (AM), double-sideband suppressed-carrier (DSBSC) modulation, and demodulation techniques.

---
### Materials / Components Used
- Emona Telecoms-Trainer 101 (ETT-101)
- Dual Channel 20MHz Oscilloscope
- ETT-101 Oscilloscope Leads
- ETT-101 Patch Leads

---
## Laboratory Experiment 1: Oscilloscope Setup and Configuration
This laboratory exercise establishes foundational skills in operating and configuring oscilloscopes for signal analysis. It covers proper setup procedures, adjustment of time and voltage scales, and accurate interpretation of waveform characteristics. Mastery of these techniques is essential for precise measurement, signal visualization, and troubleshooting in analog and communication systems.

### Oscilloscope Configuration
The oscilloscope was configured to accurately observe the input signals by setting the following parameters:
- Vertical Attenuation: 1V/div
  - This was done to ensure proper scaling of signal amplitude on the display.
- Horizontal Timebase: 0.5ms/div
  - The timebase calibration was locked to the detent position to allow clear observation and measuring of the period.
- Trigger Source: Channel 1 with AC Coupling
  - This is to synchronize the waveform display and filter out any DC offset.

These settings provide a reliable foundation for analyzing signal characteristics in subsequent amplitude modulation and demodulation experiments.

### Oscilloscope Display
<details>
  <summary>Experiment 1 Result</summary>
  
![Experiment 1 Oscilloscope Setup](Simulation_images/Exp1-Waveforms/Exp1_Waveform.jpg)
</details>

---
## Laboratory Experiment 2: Introduction to the Emona Telecoms Trainer 101
This laboratory experiment focuses on the Emona Telecoms Trainer 101 (ETT 101), a modular educational platform designed to provide hands-on experience in analog and digital communication systems. It enables practical exploration of signal generation, modulation, and measurement in a controlled laboratory environment.

### ETT-101 Modules
- **Master Signals Module**: Provides an AC signal generator with six outputs, including three analog and three digital signals, for a variety of test and measurement applications.
  
- **Speech Module**: Enables the use and analysis of speech-generated signals instead of standard sine waves, allowing practical exploration of real-world signal behavior.
  
- **Buffer Module**: Functions as an amplifier to increase signal amplitude while maintaining waveform integrity, supporting accurate measurement and signal processing.
  
- **Adder Module**: Combines two or more input signals into a single output, facilitating experiments involving signal superposition and modulation.
  
- **Phase Shifter Module**: Allows precise adjustment of signal phase, essential for phase-sensitive measurements and modulation experiments.
  
- **Voltage Controlled Oscillator (VCO) Module**: Generates an output signal whose frequency is directly controlled by an input voltage, enabling experiments in frequency modulation, signal synthesis, and other variable-frequency applications.

### Circuit Diagram
<details>
  <summary>Experiment 2 Result</summary>

**Figure 2.1-2: Master Signal Module**

![Experiment 2 Master Signal](Diagrams/Exp2-Diagrams/Exp2_Fig2.1-2.jpg)


**Figure 2.1-8: Buffer Module**

![Experiment 2 Buffer Modulel](Diagrams/Exp2-Diagrams/Exp2_Fig2.1-8.jpg)


**Figure 2.2-2: Adder Module**

![Experiment 2 Adder Modulel](Diagrams/Exp2-Diagrams/Exp2_Fig2.2-2.jpg)


**Figure 2.2-4: Phase Shifter Module**

![Experiment 2 Phase Shifter Modulel](Diagrams/Exp2-Diagrams/Exp2_Fig2.2-4.jpg)


**Figure 2.3-2: VCO Module**

![Experiment 2 VCO Modulel](Diagrams/Exp2-Diagrams/Exp2_Fig2.3-2.jpg)

</details>

### Oscilloscope Display
<details>
  <summary>Experiment 2 Results</summary>

**Master Signal: 2KHz signal**

![2KHz Signal](Simulation_images/Exp2-Waveforms/Exp2_2KHz.jpg)


**Master Signal: 100KHz sine and 100KHz cosine**

![100KHz Signal](Simulation_images/Exp2-Waveforms/Exp2_100KHz_sine_cos.jpg)


**Buffer Module Output**

![Buffer Module Output](Simulation_images/Exp2-Waveforms/Exp2_Buffer.jpg)


**Buffer Module Output with Low Gain Settings**

![Buffer Module Output 2](Simulation_images/Exp2-Waveforms/Exp2_LowBufferGain.jpg)


**Adder Module Output**

![Adder Module Output](Simulation_images/Exp2-Waveforms/Exp2_Adder.jpg)

</details>

---
## Laboratory Experiment 5: Double-Sideband Suppressed-Carrier (DSBSC) Signal Generation
This laboratory exercise focuses on the generation of double-sideband suppressed-carrier (DSB-SC) signals, a key technique in analog communication systems. The experiment emphasizes the concept of carrier suppression, signal spectrum observation, and the practical application of efficient modulation techniques, providing a bridge between theoretical knowledge and hands-on signal generation.

### DSBSC Characteristics
- The generated DSBSC waveform had no visible carrier component on the oscilloscope.
- The amplitude of the DSBSC signal is proportional to the product of the message signal and carrier.
- Changing the message amplitude changes the overall amplitude of the DSBSC signal but does not change its frequency content.
- Power efficiency is higher than standard AM as DSBSC eliminates the carrier, which does not carry information.


### Circuit Diagram
<details>
  <summary>Experiment 5 Diagrams</summary>

**Figure 3: DSBSC Signal**

![Experiment 5 DSBSC Signal](Diagrams/Exp5-Diagrams/Exp5_Fig3.jpg)


**Figure 8: DSBSC with adjustable message amplitude**

![Experiment 5 Adjustable Message Amplitude](Diagrams/Exp5-Diagrams/Exp5_Fig8.jpg)

</details>

### Oscilloscope Display
<details>
  <summary>Experiment 5 Results</summary>

**DSBSC Signal**

![DSBSC Signal](Simulation_images/Exp5-Waveforms/Exp5_DSBSC.jpg)


**DSBSC Signal with Low Buffer Gain Settings**

![DSBSC Signal Low gain](Simulation_images/Exp5-Waveforms/Exp5_LowGain.jpg)


**DSBSC Signal with High Buffer Gain Settings**

![DSBSC Signal High gain](Simulation_images/Exp5-Waveforms/Exp5_HighGain.jpg)

</details>

### Observation
In this experiment, it was observed that a DSBSC signal can be generated by multiplying the message signal with a carrier. Furthermore, increasing the gain of the buffer module resulted in a proportional increase in the amplitude of both the message signal and the resulting DSBSC waveform. This demonstrates that the amplitudes of the message and DSBSC signals are directly proportional. However, excessive gain may lead to waveform distortion or clipping, highlighting the importance of maintaining appropriate signal levels.

---
## Laboratory Experiment 6: Amplitude Modulation (AM) Demodulation Techniques
This segment emphasizes methods for recovering original baseband signals from AM waveforms. Envelope detection and product detection techniques are applied, and the resulting signals are analyzed for accuracy and fidelity. The work provides insight into practical signal reception, processing, and evaluation in communication systems.

### AM Demodulation Techniques

**Envelope Detector**
- An envelope detector is a simple AM demodulator that extracts the amplitude variations (envelope) of an AM signal by using a rectifier and a low pass-filter. Envelope Detection provides an easy way to recover message signals however it is prone to wave distortion, especially at high gain settings, and the recovered signal may contain more noise.

**Product Detector**
- A product detector multiplies the incoming AM signal with a locally generated carrier. This method recovers the message signal more accurately because it uses the carrier reference to reconstruct both amplitude and phase information. When product detection is used, high gain settings can still be handled without much distortion and noise performance is generally better.

### Circuit Diagram
<details>
  <summary>Experiment 6 Diagrams</summary>

**Figure 3: AM Signal**

![Experiment 6 AM Signal](Diagrams/Exp6-Diagrams/Exp6_Fig3.jpg)


**Figure 5: Envelope Detector**

![Experiment 6 Envelope Detector](Diagrams/Exp6-Diagrams/Exp6_Fig5.jpg)


**Figure 9: Product Detector**

![Experiment 6  Product Detector](Diagrams/Exp6-Diagrams/Exp6_Fig9.jpg)

</details>

### Oscilloscope Display
<details>
  <summary>Experiment 6 Results</summary>

**Recovering message using Envelope Detector**

![Envelope Detector](Simulation_images/Exp6-Waveforms/Exp6_AMEnvelope.jpg)


**Recovering message using Envelope Detector with high gain settings**

![Envelope Detector with high gain](Simulation_images/Exp6-Waveforms/Exp6_AMEnvelope-Crosstalk.jpg)

**Recovering message using Product Detector**

![Product Detector](Simulation_images/Exp6-Waveforms/Exp6_AMProductD.jpg)


**Recovering message using Product Detector with high gain settings**

![Product Detector with high gain](Simulation_images/Exp6-Waveforms/Exp6_AMProductD2.jpg)

</details>

### Observation
During this experiment, I learned that a message signal can be recovered using two main demodulation techniques: the envelope detector and the product detector. The envelope detector was able to recover the message signal easily, but it exhibited distortion at higher gain settings. In contrast, the product detector provided a more accurate recovery, maintaining signal integrity even at higher gain settings. This demonstrates that the product detector is a more effective demodulation method as it offers a higher signal fidelity and reduced waveform distortion.

---
## Learnings Summary
In these experiments, I learned how to generate, observe, and demodulate communication signals, which enhanced both my theoretical knowledge and practical skills in signal measurement and waveform analysis. Additionally, I also learned about the efficiency and performance of the different modulation and demodulation techniques. As the experiment progressed, we were able to investigate both the appropriate modulation and overmodulation of signals as well as the differences in message recovery. This demonstrated the significance of understanding the proper transmission and demodulation of signals in order to be able to prevent and troubleshoot issues when working at actual sites.

