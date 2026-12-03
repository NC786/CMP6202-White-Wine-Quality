# CMP6202: Predicting White Wine Quality

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-Educational-lightgrey.svg)](#license)

Predictive modelling of **white wine quality** using Ridge regression and random forest regression for the **CMP6202 Artificial Intelligence and Machine Learning** project.

## Overview

This project explores a machine-learning approach to predicting wine quality from physicochemical properties. It compares two regression models:

- **Ridge regression** — a regularised linear model
- **Random forest regression** — an ensemble-based non-linear model

The workflow includes data loading, exploratory analysis, preprocessing, model training, prediction, and model evaluation.

## Dataset

The project uses the [White Wine Quality dataset](https://archive.ics.uci.edu/dataset/186/wine+quality) from the UCI Machine Learning Repository.

- **Observations:** 4,898
- **Features:** 11 physicochemical variables
- **Target:** Wine quality score
- **Formats:** XLSX and CSV

The dataset files are stored in this repository as [`winequality-white.xlsx`](winequality-white.xlsx) and [`winequality-white.csv`](winequality-white.csv). The CSV is convenient for loading the data in Google Colab or with pandas.

**Dataset attribution and licence**

The White Wine Quality dataset was obtained from the UCI Machine Learning Repository and is licensed under the Creative Commons Attribution 4.0 International (CC BY 4.0) licence.

- **Dataset authors:** Cortez, P., Cerdeira, A., Almeida, F., Matos, T. and Reis, J. (2009).
- **Dataset source:** https://doi.org/10.24432/C56S3T

## Models

| Model | Purpose |
|---|---|
| Ridge Regression | Establishes a regularised linear baseline |
| Random Forest Regression | Captures non-linear relationships and feature interactions |

## Results

Testing-set performance for the final experiments:

| Model | Testing MAE | Testing RMSE |
|---|---:|---:|
| Baseline | 0.6482 | 0.9151 |
| Initial Ridge | 0.5974 | 0.7793 |
| Tuned Ridge | 0.5978 | 0.7798 |
| Initial random forest | 0.5589 | 0.7275 |
| Tuned random forest | 0.5589 | 0.7275 |

The model comparison and detailed findings are documented in [`CMP6202_White_Wine_Quality.ipynb`](CMP6202_White_Wine_Quality.ipynb).

## Project Structure

```text
.
├── CMP6202_White_Wine_Quality.ipynb  # Analysis and modelling notebook
├── winequality-white.csv             # UCI white wine dataset in CSV format
├── winequality-white.xlsx            # UCI white wine dataset in Excel format
└── README.md                         # Project documentation
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/NC786/CMP6202-White-Wine-Quality.git
cd CMP6202-White-Wine-Quality
```

### 2. Install dependencies

```bash
pip install jupyter pandas numpy matplotlib seaborn scikit-learn openpyxl
```

### 3. Run the notebook

```bash
jupyter notebook CMP6202_White_Wine_Quality.ipynb
```

## Requirements

The analysis uses common Python data science packages, including:

- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- openpyxl
- Jupyter Notebook

## Author

**NC786**

## License

This project is for educational purposes as part of the CMP6202 Artificial Intelligence and Machine Learning module. The dataset itself is licensed under CC BY 4.0; see the attribution above and the [UCI dataset page](https://archive.ics.uci.edu/dataset/186/wine+quality) for licence terms.
