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
  
![Experiment 1 Oscilloscope Setup](Simulation_images/Exp1/Exp1_Waveform.jpg)
</details>

---
## Laboratory Experiment 2: Introduction to the Emona Telecoms Trainer 101
This laboratory experiment focuses on the Emona Telecoms Trainer 101 (ETT 101), a modular educational platform designed to provide hands-on experience in analog and digital communication systems. It enables practical exploration of signal generation, modulation, and measurement in a controlled laboratory environment.

### ETT-101 Modules
- Master Signals Module: Provides an AC signal generator with six outputs, including three analog and three digital signals, for a variety of test and measurement applications.
- Speech Module: Enables the use and analysis of speech-generated signals instead of standard sine waves, allowing practical exploration of real-world signal behavior.
- Buffer Module: Functions as an amplifier to increase signal amplitude while maintaining waveform integrity, supporting accurate measurement and signal processing.
- Adder Module: Combines two or more input signals into a single output, facilitating experiments involving signal superposition and modulation.
- Phase Shifter Module: Allows precise adjustment of signal phase, essential for phase-sensitive measurements and modulation experiments.
- Voltage Controlled Oscillator (VCO) Module: Generates an output signal whose frequency is directly controlled by an input voltage, enabling experiments in frequency modulation, signal synthesis, and other variable-frequency applications.

### Diagrams and Oscilloscope Display
<details>
  <summary>Experiment 2 Result</summary>
  
**Master Signal Module**
|  | Circuit Diagram | Oscilloscope Display |
| 2KHz SINE | ![Experiment 1 Oscilloscope Setup](Circuit_Diagram/Exp2/Exp2_Fig2.jpg) | ![Experiment 1 Oscilloscope Setup](Simulation_images/Exp2/Exp2_MS2KHz.jpg) |
| 100KHz SINE | ![Experiment 1 Oscilloscope Setup](Simulation_images/Exp1/Exp1_Waveform.jpg) | ![Experiment 1 Oscilloscope Setup](Simulation_images/Exp1/Exp1_Waveform.jpg) |
| 100KHz COSINE | ![Experiment 1 Oscilloscope Setup](Circuit_Diagram/Exp2/Exp2_Fig2.jpg) | ![Experiment 1 Oscilloscope Setup](Simulation_images/Exp2/Exp2_MS2KHz.jpg) |

</details>


