# Advanced Supervised Learning

This repository contains the work for the Advanced Supervised Learning assignment. It covers regression, classification, decision trees, logistic regression, bias-variance analysis, cross-validation, and feature selection.

## Requirements

- Python 3.11.9
- Jupyter Notebook
- Git

## Project Setup

### 1. Clone the repository

```bash
git clone https://github.com/tsion-bekalu/ML-Supervised-Learning.git
cd ML-Supervised-Learning
```

### 2. Create a virtual environment

The project uses Python 3.11.9.

```bash
py -3.11 -m venv lab3-env
```

### 3. Activate the environment

On Windows:

```bash
lab3-env\Scripts\activate
```

### 4. Install the required packages

```bash
python -m pip install --upgrade pip
pip install numpy pandas matplotlib scikit-learn jupyter
```

### 5. Start Jupyter Notebook

```bash
jupyter notebook
```

Open the assignment notebook in your browser and run the cells.

## Dataset

The project uses two datasets:

- `rentals.csv` – Contains 3,000 synthetic rental listings.
- `rentals_truth.csv` – Contains 500 additional listings used for bias-variance analysis.

Place both CSV files in the project folder before running the notebooks.

## Topics Covered

- Logistic regression from scratch using NumPy
- Linear regression using normal equations
- Decision tree classification and regression
- Regularization
- Multicollinearity and VIF
- Bias-variance trade-off
- Cross-validation
- Feature selection and data leakage
- Combining regression and classification

## Environment

- Python: 3.11.9
- Virtual environment: `lab3-env`
- Libraries: NumPy, Pandas, Matplotlib, Scikit-learn, Jupyter

The virtual environment folder is excluded from Git using `.gitignore`. Install the required packages using the commands above instead of copying the environment folder.