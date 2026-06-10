# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [1.0.0] - 2025-01-01
### Added
- Pixel-wise satellite image classification pipeline using XGBoost
- Local Binary Pattern (LBP) feature extraction across multiple configurations (radius, n_points)
- Pseudocolor (RGB channel) feature extraction
- Combined LBP + Color feature vectors for improved classification accuracy
- Sobel edge detection operator integration for additional texture features
- Entropy-based statistical texture analysis features
- Multi-scale LBP experiments for noise and compression robustness evaluation
- BPG (Better Portable Graphics) compression simulation pipeline
- Gaussian noise simulation across multiple sigma levels (25, 50, 100)
- XGBoost model training with configurable hyperparameters (n_estimators, max_depth, eta)
- XGBoost hyperparameter optimization notebook
- Model evaluation across different feature configurations (`LBP+Color+XGBoost_evaluate_rf_config.ipynb`)
- Comparison with Neural Network and traditional OOP classifiers
- Pixel sampling strategy with configurable `pixel_sample_percentage`
- Full classification mask generation and RGB visualization
- Accuracy, Precision, Recall, F1-score evaluation against ground-truth masks
- RSSCN7 dataset integration (7-class remote sensing scene dataset)
- Sentinel-2 satellite imagery support (SS1, SS2, SS3, SS4 scenes)
- Structured CSV result logging (`Full_Research_Results_*.csv`)
- Utility notebooks: pixel count statistics, mask difference visualization, LBP validation
- `requirements.txt` with all dependencies
- MIT License
