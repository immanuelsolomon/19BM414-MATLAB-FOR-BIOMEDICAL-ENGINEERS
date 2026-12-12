EXPERIMENT 9: Simulink Model for Physiological Systems

AIM:

To create and simulate a simple closed-loop physiological system using Simulink.

INPUT:

No external dataset is required. Inputs are the reference step, controller gain, transfer function, solver and simulation time.

INPUT FILE / PARAMETERS:

File name / model:Simulink model / MATLAB script


THEORY / PRINCIPLE:

Simulink represents dynamic systems as connected blocks. The model contains a reference input, error summation, proportional controller, physiological plant, sensor feedback and Scope.


PROCESSING FLOWCHART:


<img width="1900" height="532" alt="image" src="https://github.com/user-attachments/assets/742c6aa6-3f3d-41ac-aa8b-ac3e8fa43fff" />


PROCEDURE:

Open or create the Simulink model.

Add Step, Sum, Gain, Transfer Function, Scope and feedback blocks.

Connect the forward and feedback paths.

Set the solver and stop time.

Run the simulation.

Inspect the Scope waveform.

Record response characteristics and attach the block diagram.

OBSERVATIONS:

Model name = Biomedical_Physiological_Feedback

Controller gain = 2

Plant = 1/(5s+1)

Simulation time = 30 s

RESULT:

The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.
