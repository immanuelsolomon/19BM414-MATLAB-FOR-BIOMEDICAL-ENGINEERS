EXPERIMENT 7: Blood Pressure Regulation Models

AIM:

To simulate simplified negative-feedback regulation of blood pressure and study disturbance rejection.

INPUT:

No external dataset is required. Inputs are reference BP, initial BP, controller gain, time constant and disturbance.

INPUT FILE / PARAMETERS:

File name / model:MATLAB variables

THEORY / PRINCIPLE:

A feedback controller compares measured pressure with a desired reference. The controller produces a compensatory signal. A temporary disturbance demonstrates how the closed loop responds and returns toward the reference.

PROCESSING FLOWCHART:

<img width="1900" height="532" alt="image" src="https://github.com/user-attachments/assets/04012b1a-b9f0-44db-af18-10f1f2eb9b52" />


PROCEDURE

Set reference and initial pressure.

Create a temporary disturbance.

Calculate pressure error.

Generate a proportional control signal.

Simulate the physiological plant.

Plot reference and controlled pressure.

Compare several controller gains.

OBSERVATIONS:

Reference BP = 100.0 mmHg

Feedback gain = 2.00

Minimum BP during disturbance = 95.01 mmHg

Final BP = 100.00 mmHg

RESULT:

The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.
