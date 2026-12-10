EXPERIMENT 3: Tumor Segmentation Using Thresholding and Region Growing


AIM:

To segment a tumor-like region from a medical image using thresholding and region growing.

INPUT:

A de-identified teaching medical image such as tumor_sample.png. It may be grayscale or RGB

INPUT FILE/PARAMETERS:

File name/model: tumor_sample.png

THEORY/PRINCIPLE:

Thresholding separates pixels by intensity. Region growing begins from a seed pixel and adds neighbouring pixels whose intensity is sufficiently similar. The two methods illustrate different approaches to image segmentation.

PROCESSING FLOWCHART:

<img width="1900" height="532" alt="image" src="https://github.com/user-attachments/assets/55aab6ea-4cab-410e-b81d-c0f5c8ba3a40" />


PROCEDURE:

Read the image.
Convert to grayscale and normalize.
Smooth the image.
Apply global thresholding and morphological cleaning.
Select a seed point.
Perform four-connected region growing.
Display both masks and the boundary overlay.
Calculate segmented areas.


OBSERVATION:

Input file = tumor_sample.mat

Image dimensions = 256 x 256 pixels

Threshold value = 0.62

Region-growing threshold = 0.62

Seed point = (165, 110)


RESULT:

The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.

FINAL VALUE:

Thresholding segmented area = 1139 pixels

Region-growing segmented area = 1121 pixels
