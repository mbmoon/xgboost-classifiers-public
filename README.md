# XGBoost Classifiers for Remote Sensing

<p align="center">
  <a href="https://github.com/For2natop1ua/xgboost-classifiers-public/blob/master/LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT license">
  </a>
  <a href="https://www.python.org/downloads/">
    <img src="https://img.shields.io/badge/python-3.13%2B-blue" alt="Python 3.13+">
  </a>
</p>

<p align="center">
  <b>M. A. Rybnytskyi</b> · <a href="https://dict.khai.edu/">Department of Information and Communication Technologies</a>, National Aerospace University «Kharkiv Aviation Institute»
</p>

This repository contains research and implementation of image classifiers based on feature extraction and the XGBoost algorithm, specifically tailored for remote sensing data (e.g., Sentinel-2).

## Project Overview

The core objective is to evaluate the robustness of various classification pipelines under challenging conditions such as **additive noise** and **lossy compression** (BPG). The project explores the combination of:
- **Local Binary Patterns (LBP)** for texture description.
- **Sobel Operators** for edge detection.
- **Entropy** for statistical texture analysis.
- **Color features** (RGB/NIR channels).
- **XGBoost** as the primary classification engine.

## Notebooks Description

The Jupyter notebooks are categorized into several functional groups:

### 🔬 Main Research & Classifiers
- **`LBP+Color+XGBoost vs NN vs OOP.ipynb`**: Comprehensive comparison between XGBoost-based classifiers, Neural Networks, and traditional methods under noise and compression.
- **`multy_LBP_Sobel_Opt_Entropy_...`**: Research on multi-scale LBP combined with Sobel and Entropy for improved semantic segmentation (e.g., water vs. vegetation).
- **`XGBoost vs OOP.ipynb`**: Comparative analysis of XGBoost performance against other classification paradigms.

### 🖼️ Image Preprocessing
- **`Prepare images BPG + OOP.ipynb`**: Utilities for handling BPG compression and preparing datasets for training/validation.
- **`Prepare images wise-component...`**: Specialized component-wise image preparation scripts.

### ⚙️ Optimization & Evaluation
- **`LBP+Color+XGBoost tree model optimization.ipynb`**: Hyperparameter tuning for XGBoost models.
- **`LBP+Color+XGBoost_evaluate_rf_config.ipynb`**: Performance evaluation across different model configurations.

### 🛠️ Validation & Utilities
- **`Validate LBP.ipynb` / `Validate channel order.ipynb`**: Sanity checks for feature extraction and data integrity.
- **`Calculate number of pixels.ipynb`**: Statistics on class distribution.
- **`Mask difference.ipynb`**: Tools for visualizing and quantifying differences between classification masks.

## Installation

```bash
pip install -r requirements.txt
```

Refer to individual notebooks for specific experimental setups and results stored in the `.csv` files.
