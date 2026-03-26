# MediCost_AI

## Overview

MediCost_AI is a comprehensive machine learning project focused on predicting medical insurance costs and classifying patient risk levels. The project analyzes medical insurance data to identify key factors influencing healthcare expenses and builds predictive models for both regression (cost prediction) and classification (risk assessment) tasks.

## Features

- **Data Processing & Exploration**: Loads and cleans medical insurance data, handles missing values and duplicates
- **Exploratory Data Analysis (EDA)**: Comprehensive visualizations including distribution plots, scatter plots, and correlation heatmaps
- **Feature Engineering**: Preprocessing pipeline with scaling and encoding for numerical and categorical features
- **Regression Models**: Linear Regression and Polynomial Regression for cost prediction
- **Classification Models**: Logistic Regression, Perceptron, Decision Tree, and Multi-Layer Perceptron for risk classification
- **Model Evaluation**: Comparative analysis using metrics like RMSE, MAE, R², Accuracy, Precision, Recall, F1-score, and AUC-ROC
- **Hyperparameter Tuning**: Optimization for Decision Tree and MLP models

## Installation

### Prerequisites
- Python 3.7 or higher
- Jupyter Notebook or JupyterLab

### Dependencies
Install the required Python packages using pip:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn kagglehub
```

## Usage

1. Clone or download the project repository.
2. Open the Jupyter notebook `Dev_ MediCostAI.ipynb` in Jupyter Notebook or JupyterLab.
3. Run the cells sequentially to:
   - Load the medical insurance dataset from Kaggle
   - Perform data cleaning and exploratory data analysis
   - Train and evaluate regression and classification models
   - View visualizations and comparative results

The notebook is self-contained and includes all necessary code for data loading, preprocessing, model training, and evaluation.

## Data Source

The project uses the Medical Insurance Cost Prediction dataset from Kaggle, available at: `rahulvyasm/medical-insurance-cost-prediction`. The dataset is automatically downloaded using the `kagglehub` library.

## Key Findings

- **Smoker status** is the strongest predictor of high medical charges
- **Age** shows a clear linear trend with charges, split into distinct tiers based on health factors
- **BMI** significantly increases charges for smokers; minimal impact for non-smokers
- High-risk patients are defined as those with charges above the 75th percentile

## Models & Evaluation

### Regression Models
- **Linear Regression**: Baseline model for cost prediction
- **Polynomial Regression (Degree 2)**: Captures non-linear relationships

### Classification Models
- **Logistic Regression**: Probabilistic baseline classifier
- **Perceptron**: Linear classifier
- **Decision Tree Classifier**: Recommended with max_depth=5 for interpretability
- **Multi-Layer Perceptron (MLP)**: Neural network for complex patterns

### Recommendations
- For interpretability: Use Decision Tree (max_depth=5)
- For maximum performance: Use MLP
- Prioritize recall in healthcare applications to identify high-risk patients

## Project Structure

- `Dev_ MediCostAI.ipynb`: Main Jupyter notebook containing the complete analysis and modeling workflow
- `README.md`: This file

## License

This project is for educational and research purposes. Please refer to the dataset license on Kaggle for data usage terms.
