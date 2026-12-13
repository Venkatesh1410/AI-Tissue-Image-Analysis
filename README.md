# Breast tissue, read as numbers

A patch-based computer-vision pipeline for gross breast-tissue photographs. It turns texture and colour into features a classifier can use, after direct tumour segmentation proved unreliable.

**Venkatesh Mishra** · [GitHub](https://github.com/Venkatesh1410)  
Supervisors: **Dr. Abhishek Raj** (IIT Patna) and **Dr. Shreekanth Bharti** (AIIMS Patna)

> **In plain words.** After breast-cancer surgery, the removed tissue is first judged by eye, and fat or scar tissue can look like tumour. I built a closed camera chamber so every specimen is photographed under the same light, then a classifier that labels small squares of the photo as cancer or not. In the five-photo pilot it flagged all 46 cancer squares, with 6 false alarms among 31 healthy ones. Walkthrough with pictures: [venkatesh1410.github.io](https://venkatesh1410.github.io/#tissue).

Gross examination still depends on what a person sees. Fat and fibrous tissue often look like tumour. This project measures the specimen instead: local texture, colour, and structure, scored patch by patch. It is a second look for the record, not a diagnosis.

| | |
|---|---|
| Specimens in the pilot | **5** photographs: 3 malignant, 1 non-cancerous, 1 phyllodes |
| Patches | **about 77** overlapping patches from each photograph |
| Patch-level result | **about 90%** accuracy on the pilot matrix |
| Missed cancer patches | **0** (46 found, 6 false alarms, 25 correctly called non-cancer) |

The matrix below is that pilot. It sums to 77 patches, so the percentage describes this small set, not a hospital trial.

![Patch-level confusion matrix: 25 true non-cancer, 6 false cancer calls, 0 missed cancer, 46 true cancer](docs/images/confusion_matrix.png)

## The imaging chamber

A gross specimen is not a stable picture. The same tissue, shot at another angle or under another lamp, moved the measured features by about 8–15%. Fat and fibrous regions then looked like tumour, so a model can learn the room instead of the disease.

The chamber is a 35 cm cube that removes that variable at the camera. Sixteen LEDs and the camera stay where they were calibrated. The specimen sits 32 cm below the lens, on a green cloth spread flat on the tray, and the frame is saved at 1024 × 1024. The tray is cleaned between specimens. Two photographs can then be compared, because the light and the distance did not change. Colour correction comes after that. It cannot repair a photograph that was never taken the same way.

<p>
<img src="docs/images/chamber_front.jpg" width="31%" alt="Front of the imaging chamber, camera mounted on top">
<img src="docs/images/chamber_side.jpg" width="31%" alt="Side of the imaging chamber, specimen drawer closed">
<img src="docs/images/chamber_tray.jpg" width="31%" alt="Specimen tray inside the imaging chamber">
</p>

The build, the lock on the camera, and the cloth protocol are in the [imaging chamber note](docs/imaging_chamber.md).

## Why patches, not a drawn tumour outline

The first method tried to cut the tumour out of the photograph with colour and thresholding. It did not hold. Pale tumour and yellow fat share brightness and colour, so the outline jumped onto benign tissue. The same specimen, photographed at another angle or under other light, shifted the measured features by about 8–15%.

The method that was kept does not need a perfect outline.

![Pipeline from the tissue photograph to classification](docs/images/workflow.png)

1. **Background removal.** GrabCut lifts the specimen off the tray and cloth. Morphology cleans small gaps.
2. **Region of interest.** Analysis stays on the central 80–90% of the tissue, away from the lit edge.
3. **Patches.** About 77 squares per image, overlapped by 50%, so a detail on a border is not cut in half.
4. **Features.** GLCM texture (contrast, dissimilarity, homogeneity, energy, correlation, ASM), local binary patterns, Shannon entropy, plus HSV and LAB colour. Edge density helps separate fibrous tumour from smooth fat.
5. **Scale.** Min-max normalisation puts every feature on 0–1, so a large number cannot dominate.
6. **Classifier.** Random forest and SVM on those features. A multi-scale CNN and an ensemble with the forest are the next step, not part of this result.

Full steps: [why segmentation failed](<docs/Methodology — Initial Segmentation-Based Approach (Failed Approach).md>) and [the patch method](<docs/Methodology — Final Patch-Based Approach (Current Approach).md>).

## What the model actually used

Local texture came first. The strongest single feature was an LBP pattern (`lbp_0`), then the spread of HSV saturation (`hsv_std_s`). Colour variation mattered, but it did not replace texture.

![Top features: LBP patterns, then HSV and LAB colour statistics](docs/images/feature_importance.png)

| Step | What it looks like |
|---|---|
| Specimen isolated from the tray | ![Background removal](docs/images/background_removal.png) |
| One photograph cut into overlapping squares | ![Patch extraction](docs/images/patch_extraction.png) |
| Texture across a cancer specimen | ![GLCM across patches](docs/images/glcm_graph.png) |
| Colour across the same specimen | ![HSV across patches](docs/images/hsv_graph.png) |

The counts, the plots, and the reading of each figure are in the [results note](docs/results.md).

## Read this repository

| | |
|---|---|
| [Project summary](docs/project_overview.md) | The clinical problem in one page |
| [Imaging chamber](docs/imaging_chamber.md) | The 35 cm cube, the lights, and why the photograph has to be taken the same way |
| [Initial segmentation approach](<docs/Methodology — Initial Segmentation-Based Approach (Failed Approach).md>) | The outline method, and why it was dropped |
| [Final patch-based approach](<docs/Methodology — Final Patch-Based Approach (Current Approach).md>) | The pipeline behind the numbers above |
| [Experimental results](docs/results.md) | Matrix, texture plots, feature ranks |
| [Example notebook](basic_ml_workflow.ipynb) | Public sketch of the workflow |
| [Overview slides](docs/overviews/Breast_Cancer_Tissue_Analysis_Overview.pdf) | Three-page project overview |
| [Chamber and pipeline slides](docs/overviews/Breast_Tissue_AI_Presentation.pdf) | The imaging chamber, then the patch pipeline |
| [Classification talk](docs/overviews/Cancer_Tissue_Classification_Overview.pdf) | Why the features have to survive a change of light |
| [Write-up](docs/overviews/Cancer_Cell_Detection_Writeup.docx) | Full method and the patch-level results |

## Stack

Python, OpenCV, scikit-image, scikit-learn, NumPy, pandas, Matplotlib. The packages used for the public notebook are listed in [docs/requirements.txt](docs/requirements.txt).

## What this is not

Five photographs from one setting. The 90% figure is patch-level on that pilot, with no missed cancer patch and six false alarms. It has not been tested as a clinical device, and a larger set is required before the same numbers can be claimed on whole specimens. A multi-scale network and a fused ensemble are planned, not reported here.

Some implementation detail, the full image set, and the trained weights are withheld while a patent is prepared. The pages above are the method, the figures, and the pilot result.
