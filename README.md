
# Healthcare Data Quality Improvement Using Machine Learning

A machine learning-based approach to improving healthcare data quality and evaluating its impact on predictive modeling using the Chronic Kidney Disease (CKD) dataset.

## 📌 Project Overview

This project explores the implementation of machine learning-based strategies for improving healthcare data quality, focusing on three key dimensions:

- **Accuracy** — Identifying potentially invalid values and detecting anomalies.
- **Completeness** — Handling missing values using K-Nearest Neighbors (KNN) Imputation.
- **Reusability** — Supporting reproducible data processing and machine learning experiments.

The project also evaluates how different preprocessing strategies and hyperparameter tuning affect the classification performance of Random Forest and LightGBM.

## 🎯 Project Objectives

- Identify and address data quality issues in healthcare datasets.
- Improve data completeness through missing value imputation.
- Detect potential anomalies using unsupervised machine learning.
- Evaluate the impact of data preprocessing on model performance.
- Compare baseline and optimized machine learning models.
- Support reproducibility through experiment tracking and documentation.

## 📊 Dataset

The dataset used in this project is the **Chronic Kidney Disease Dataset**, obtained from Kaggle.

| Description | Value |
|---|---|
| Number of observations | 400 |
| Total columns | 26 |
| Predictor features | 24 |
| Target variable | Classification |
| Target classes | CKD and Not CKD |
| Initial missing values | 1,009 |
| Initial data completeness | 89.49% |

**Dataset source:** [Chronic Kidney Disease Dataset - Kaggle](https://www.kaggle.com/datasets/mansoordaku/ckdisease)

## ⚙️ Project Workflow

1. **Data Acquisition and Assessment**
   - Dataset acquisition
   - Exploratory data analysis
   - Missing value and duplicate assessment
   - Initial data quality evaluation

2. **Data Cleaning and Missing Value Treatment**
   - Data type conversion
   - Categorical encoding
   - Plausibility screening
   - KNN Imputation (k = 5)

3. **Anomaly Detection**
   - Isolation Forest
   - Local Outlier Factor (LOF)
   - Anomaly comparison using Jaccard Index

4. **Data Standardization and Feature Engineering**
   - StandardScaler
   - Correlation analysis
   - Principal Component Analysis (PCA)

5. **Baseline Predictive Modeling**
   - Random Forest
   - LightGBM
   - Preprocessing scenario comparison

6. **Hyperparameter Tuning and Experiment Tracking**
   - RandomizedSearchCV
   - 5-fold cross-validation
   - MLflow experiment tracking

7. **Model Evaluation**
   - Accuracy, Precision, Recall, and F1-score
   - ROC AUC and Average Precision
   - Brier Score
   - Confusion Matrix
   - Permutation Importance
   - Bootstrap Confidence Interval

## 🛠️ Technologies and Libraries

- Python
- Jupyter Notebook / Google Colab
- Pandas
- NumPy
- Scikit-learn
- LightGBM
- Matplotlib
- Seaborn
- SciPy
- MLflow
- KaggleHub
- Joblib

## 📈 Results and Key Findings

### Data Quality Improvement

| Metric | Before Imputation | After Imputation |
|---|---:|---:|
| Missing values | 1,015 | 0 |
| Data completeness | 89.43% | 100% |

After data cleaning and KNN Imputation, all 24 predictor features achieved 100% completeness.

### Anomaly Detection

| Method | Detected Anomalies |
|---|---:|
| Isolation Forest | 17 |
| Local Outlier Factor | 21 |

A total of 38 observations were flagged as potential anomalies across both methods.

### Final Model Performance

| Model | Scenario | Accuracy | ROC AUC |
|---|---|---:|---:|
| Random Forest | Before Imputation | 100% | 1.000 |
| Random Forest | After Imputation | 100% | 1.000 |
| Random Forest | Tuned | 98.75% | 1.000 |
| LightGBM | Before Imputation | 100% | 1.000 |
| LightGBM | After Imputation | 98.75% | 1.000 |
| LightGBM | Tuned | 100% | 1.000 |

The experimental results indicate that improving data completeness and optimizing hyperparameters do not necessarily lead to better predictive performance. Their effectiveness depends on the characteristics of each algorithm.

These results are based on an internal test set of 80 observations and do not establish clinical reliability or generalizability.

## 🚀 Getting Started

### 1. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn "scikit-learn>=1.4" lightgbm scipy mlflow kagglehub joblib notebook
```

### 2. Open the notebook

```bash
jupyter notebook SourceProjectKD.ipynb
```

Alternatively, open the notebook using Google Colab.

### 3. Run the notebook

Execute all cells sequentially. The dataset is downloaded automatically through KaggleHub.

## 📁 Repository Structure

```text
ckd-data-quality-improvement/
├── SourceProjectKD.ipynb
└── README.md
```

## 📚 Research Reference

Jarmakovica, A. (2025). *Machine learning-based strategies for improving healthcare data quality: An evaluation of accuracy, completeness, and reusability.*

Frontiers in Artificial Intelligence, 8, 1621514.

https://doi.org/10.3389/frai.2025.1621514

## 👥 Contributors

Developed by Group 2 as part of an academic group project.

- Member 1
- Member 2
- Member 3

## ⚠️ Disclaimer

This project is intended for academic and research purposes only and is not designed for clinical diagnosis or medical decision-making.
