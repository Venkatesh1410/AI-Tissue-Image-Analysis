# Imaging chamber

A 35 cm cube built so every gross specimen is photographed under the same light, at the same distance, on the same background. The classifier should be learning tissue, not the lamp.

The same specimen, shot at another angle or under another lamp, moved the measured features by about 8–15%. Fat and fibrous regions then looked like tumour. Fixing that after the fact, with colour correction, does not undo a photograph that was taken differently. The chamber is the control at the camera.

## What was built

| | |
|---|---|
| Box | 35 cm × 35 cm × 35 cm |
| Lights | 16 LEDs. The arrangement stays where it was calibrated |
| Camera | 32 cm above the specimen. The position is locked after calibration |
| Frame | 1024 × 1024, saved as JPG or PNG |
| Background | A green cloth, spread flat on the tray |

## How a specimen is photographed

1. The camera and the LEDs stay at the calibrated position. They are not moved between specimens.
2. A clean green cloth is spread evenly across the tray.
3. The specimen is placed, the frame is taken, and the tray is cleaned before the next specimen, so stain from one case does not sit in the background of the next.

Periodic checks confirm the camera and the lights have not drifted.

## The chamber

Front, with the camera on top. Side, with the specimen drawer. The tray the specimen sits on.

<p>
<img src="images/chamber_front.jpg" width="31%" alt="Front of the imaging chamber, camera mounted on top">
<img src="images/chamber_side.jpg" width="31%" alt="Side of the imaging chamber, specimen drawer closed">
<img src="images/chamber_tray.jpg" width="31%" alt="Specimen tray inside the imaging chamber">
</p>

The slides this is taken from are [Breast tissue AI presentation](overviews/Breast_Tissue_AI_Presentation.pdf). The analysis that follows, once the photograph exists, is the [patch-based method](<Methodology — Final Patch-Based Approach (Current Approach).md>).
