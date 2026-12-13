# AI-Based Tissue Image Analysis using Patch-Based Machine Learning

Patch-based Computer Vision framework for breast tissue image analysis using feature engineering and ML classification.

---

## Overview

This project presents a research-oriented Computer Vision framework for analyzing gross breast tissue images using patch-based feature engineering and machine learning classification.

The methodology focuses on extracting meaningful texture, color, and structural information from tissue samples using:
- GLCM texture analysis
- Local Binary Patterns (LBP)
- HSV/LAB color-space analysis
- Patch-based feature engineering
- Machine Learning classification

---
## Workflow

![Workflow](docs/images/workflow.png)

---
## Key Features

- Patch-based tissue analysis
- GLCM texture extraction
- LBP feature extraction
- HSV/LAB feature analysis
- ROI-based preprocessing
- ML classification pipeline
- Feature importance analysis

---

## Repository Structure

- [Project summary](docs/project_overview.md)
- [Initial segmentation approach](<docs/Methodology — Initial Segmentation-Based Approach (Failed Approach).md>) — the first method, which did not hold up
- [Final patch-based approach](<docs/Methodology — Final Patch-Based Approach (Current Approach).md>) — the method used for the reported results
- [Experimental results](docs/results.md) — confusion matrix, texture plots, and feature importance
- [Example notebook](basic_ml_workflow.ipynb) — the public workflow sketch

---

## Results

The project demonstrated promising classification performance with strong sensitivity toward cancer tissue detection using handcrafted feature engineering approaches.

The figures and the confusion-matrix counts are in the [experimental results](docs/results.md).

---

## Research Status

This project is currently under patent preparation.

To protect intellectual property, the following are intentionally withheld:
- complete source code
- full datasets
- trained model weights
- proprietary implementation details

This repository is intended as a research showcase demonstrating:
- methodology
- workflow architecture
- feature engineering techniques
- experimental findings
- visualization outputs

rather than serving as a complete implementation release.
