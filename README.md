# Outlier Analysis: Ordinary Least Squares vs. Quantile Regression

## Project Overview

This project investigates the impact of outliers on regression modeling, with a particular focus on comparing **Ordinary Least Squares (OLS)** and **Quantile Regression**.

Using the Medical Cost Personal Dataset, the project explores how extreme observations affect regression estimates, model performance, and statistical interpretation.

The main objective is to understand whether Quantile Regression, particularly median regression, provides a more robust alternative to OLS when dealing with skewed target distributions and high-cost observations.

## Objectives

- Explore and understand the structure and distribution of the dataset.
- Identify and investigate outliers in both target and predictor variables.
- Examine relationships between explanatory variables and medical charges.
- Compare OLS and Quantile Regression at the median (τ = 0.5).
- Investigate interaction effects between BMI and smoking status.
- Evaluate model performance on unseen test data.
- Examine coefficient stability and statistical uncertainty using bootstrap resampling.

## Dataset

**Medical Cost Personal Dataset (`insurance.csv`)**

The dataset contains information about individuals and their corresponding medical insurance charges.

| Variable | Description |
|---|---|
| `age` | Age of the individual |
| `sex` | Gender |
| `bmi` | Body Mass Index |
| `children` | Number of dependents |
| `smoker` | Smoking status |
| `region` | Residential region |
| `charges` | Individual medical insurance charges (target variable) |

## Methodology

The project follows a structured statistical analysis workflow.

### 1. Data Understanding and Preparation
- Dataset inspection and descriptive statistics.
- Missing-value assessment.
- Duplicate detection and removal.
- Variable type and distribution analysis.

### 2. Exploratory Data Analysis (EDA)
- Univariate analysis of numerical and categorical variables.
- Distribution visualization.
- Examination of relationships between predictors and medical charges.
- Spearman correlation analysis.

### 3. Outlier Detection
- Identification of extreme observations using the Interquartile Range (IQR) method.
- Comparison of outlier patterns across variables.
- Investigation of the characteristics of high-cost individuals.
- Analysis of the limitations of identifying outliers using the target variable alone.

### 4. Regression Modeling

Four regression models were developed and compared:

| Model | Description |
|---|---|
| OLS Base | Ordinary Least Squares with the baseline predictors |
| Median Base | Quantile Regression at τ = 0.5 |
| OLS + Interaction | OLS including the BMI × Smoker interaction |
| Median + Interaction | Median Quantile Regression including the interaction term |

The baseline model includes age, BMI, number of children, sex, smoking status, and region.

The extended model introduces an interaction between BMI and smoking status to investigate whether the relationship between BMI and medical charges differs between smokers and non-smokers.

### 5. Statistical Inference and Robustness
- Comparison of regression coefficients.
- Examination of statistical significance.
- Investigation of coefficient changes across quantiles.
- Bootstrap resampling to assess the reliability of Quantile Regression standard errors.
- Sensitivity analysis to investigate the effect of removing high-cost observations.

### 6. Model Evaluation

Models were evaluated on a separate test set using:

- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- MAE for typical-cost observations
- MAE for high-cost observations

High-cost observations were identified using the IQR threshold calculated from the training set.

## Results

The following table summarizes the performance of the four models on the test set.

| Model | RMSE | MAE | Typical MAE | High-Cost MAE |
|---|---:|---:|---:|---:|
| OLS Base | 5,956 | 4,177 | 3,338 | 9,254 |
| Median Base | 6,323 | 3,105 | 2,857 | 4,611 |
| OLS + Interaction | 4,573 | 2,829 | 2,513 | 4,742 |
| Median + Interaction | 4,726 | **2,249** | **1,827** | 4,799 |

### Key Findings

- Median Regression achieved substantially lower MAE than baseline OLS, particularly for high-cost observations.
- Adding the BMI × Smoker interaction improved the performance of both regression approaches.
- The interaction term revealed that the relationship between BMI and medical charges differs considerably between smokers and non-smokers.
- The interaction-based median model achieved the lowest overall MAE and the lowest MAE among typical-cost observations.
- OLS with interaction achieved the lowest overall RMSE.
- Quantile Regression provided additional insights into differences across the conditional distribution that cannot be fully captured by mean regression alone.

**An important observation:** Quantile Regression is less sensitive to extreme values in the response variable than OLS, but it is not inherently robust to outliers in predictor variables or high-leverage observations.

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn
- Jupyter Notebook

## Repository Structure

```text
Outlier-Analysis/
│
├── project_full_outlier.html
├── insurance.csv
└── README.md
```

The HTML file contains the complete notebook, including code, statistical analysis, visualizations, and model evaluation results.

## How to Run

1. Clone the repository:

```bash
git clone <repository-url>
```

2. Navigate to the project directory:

```bash
cd Outlier-Analysis
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn jupyter
```

4. Open the notebook in Jupyter Notebook or JupyterLab.

The dataset file (`insurance.csv`) should be placed in the project directory.

## Contributors

- **Mahdi Taheri**
- **Mohammad Amin Tavoosi**

**Supervisor:** Dr. Vahid Rezaeitabar

---

*This project was conducted for statistical analysis and educational purposes. The dataset contains simulated medical insurance cost information and should not be interpreted as real-world medical or financial advice.*
