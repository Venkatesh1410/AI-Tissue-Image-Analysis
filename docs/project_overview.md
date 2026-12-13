# Project overview

Gross breast-tissue photographs are still read by eye. Malignant tissue, fat, and fibrous tissue can share the same pale colour, so two readers, or the same reader under different light, need not agree. This project replaces that description with measurements.

**Venkatesh Mishra.** Supervisors: Dr. Abhishek Raj (IIT Patna) and Dr. Shreekanth Bharti (AIIMS Patna).

## The photograph

The measurements only mean something if the photograph was taken the same way each time. A 35 cm imaging chamber holds the camera 32 cm above the specimen, under 16 LEDs that are not moved after calibration, with the tissue on a green cloth. Frames are 1024 × 1024. The build and the three photographs of the chamber are in the [imaging chamber note](imaging_chamber.md).

## What was tried first

Colour thresholds and a drawn tumour outline. The outline did not stay on the tumour. Fat and fibrous regions were repeatedly marked as cancer, and the same specimen under a new angle or a new light moved the feature values by about 8–15%. That method is written up in the [initial segmentation note](<Methodology — Initial Segmentation-Based Approach (Failed Approach).md>).

## What was kept

The specimen is separated from the tray with GrabCut. The central 80–90% is kept. That region is cut into about 77 overlapping patches. Each patch is described by GLCM texture, local binary patterns, entropy, and HSV and LAB colour, then scaled to 0–1. A random forest and an SVM classify the patch. The steps are in the [patch-based note](<Methodology — Final Patch-Based Approach (Current Approach).md>).

## What the pilot showed

Five photographs: three malignant, one non-cancerous, one phyllodes. On the reported patch matrix, 46 cancer patches were found, 25 non-cancer patches were correctly left alone, 6 non-cancer patches were called cancer, and no cancer patch was missed. The project overview states this as about 90% patch-level accuracy. The figure and the feature ranks are in the [results note](results.md).

The result supports a written record of the specimen. It does not replace a pathologist, and it has not been tried on a larger collection.

A multi-scale convolutional network and a fusion of that network with the forest and the SVM are future work. They are not part of the number above.
