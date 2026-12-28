# Explainable Network Intrusion Detection Using Machine Learning

## 1. Project Overview

Network intrusion detection is an important task in cybersecurity. Identifying malicious network traffic accurately can help security systems detect potential attacks and protect network infrastructure.

This project develops a multi-class network intrusion detection system using Machine Learning algorithms and Explainable AI techniques.

Using the **UNSW-NB15 dataset**, the project aims to classify network traffic into 10 categories, including normal traffic and nine types of cyberattacks.

In addition to comparing different Machine Learning models, SHAP (SHapley Additive exPlanations) is used to investigate how the selected model makes its predictions.

## 2. Project Objectives

The main objectives are:

- Explore and understand network traffic data.
- Prepare numerical and categorical features for Machine Learning.
- Develop and evaluate multiple classification models.
- Compare model performance using different evaluation metrics.
- Investigate the impact of class imbalance on classification performance.
- Apply SHAP to explain model predictions and identify influential features.

## 3. Dataset

This project uses the **UNSW-NB15 dataset**, developed by the Australian Centre for Cyber Security (ACCS).

Dataset source:

[UNSW-NB15 Dataset – Official Research Page](https://research.unsw.edu.au/projects/unsw-nb15-dataset)

The dataset contains normal network traffic and various categories of network attacks.

The official training and testing files were used separately.

| Dataset | Number of Samples |
|---|---:|
| Training Set | 175,341 |
| Testing Set | 82,332 |

The target variable is `attack_cat`, which contains 10 classes:

- Normal
- Generic
- Exploits
- Fuzzers
- DoS
- Reconnaissance
- Analysis
- Backdoor
- Shellcode
- Worms

## 4. Data Preprocessing

The following preprocessing steps were performed:

- Separated input features from the target variable.
- Removed the `id` and `label` columns from the input features.
- Applied One-Hot Encoding to categorical features.
- Applied Standard Scaling to numerical features.
- Applied Label Encoding to target classes.

The preprocessing objects were fitted using the training data and then applied to the testing data to avoid data leakage.

After preprocessing, the feature matrices contained 194 features.

## 5. Machine Learning Models

Four classification models were implemented and evaluated:

1. Random Forest
2. Random Forest with Class Weights
3. Decision Tree with Class Weights
4. XGBoost

Class weighting was used in some experiments to investigate its effect on imbalanced attack categories.

## 6. Model Evaluation and Comparison

The models were compared using Accuracy, Macro F1-score, and Weighted F1-score.

| Model | Accuracy | Macro F1 | Weighted F1 |
|---|---:|---:|---:|
| Random Forest | 75.44% | 0.46 | 0.78 |
| Random Forest Balanced | 69.21% | 0.50 | 0.74 |
| Decision Tree Balanced | 72.48% | 0.50 | 0.76 |
| XGBoost | 76.91% | 0.49 | 0.78 |

XGBoost achieved the highest accuracy among the evaluated models and was selected for further explainability analysis.

However, the results also indicate that class imbalance affects the detection of minority attack categories.

### XGBoost Per-Class F1 Scores

| Attack Category | F1-score |
|---|---:|
| Analysis | 0.00 |
| Backdoor | 0.04 |
| DoS | 0.13 |
| Exploits | 0.70 |
| Fuzzers | 0.41 |
| Generic | 0.98 |
| Normal | 0.85 |
| Reconnaissance | 0.87 |
| Shellcode | 0.48 |
| Worms | 0.49 |

These results show that although the model performs well on some categories, detecting certain minority attack classes remains challenging.

**Evaluation limitation:** The official test set was used during model comparison and selection. Therefore, the reported results are exploratory and should not be considered an unbiased final estimate of generalization performance. A separate validation set should be used for model selection, followed by a final evaluation on an untouched test set.

## 7. Explainable AI Using SHAP

To improve the interpretability of the selected XGBoost model, SHAP was applied.

The analysis was performed on 500 samples from the testing dataset.

The main purpose was to understand which features had the greatest influence on the model's predictions.

### Global Feature Importance

The following features showed the highest average SHAP importance:

| Feature | SHAP Importance |
|---|---:|
| smean | 0.659 |
| sbytes | 0.602 |
| ct_dst_src_ltm | 0.362 |
| sloss | 0.355 |
| proto_udp | 0.265 |

These results indicate that network traffic characteristics such as packet size, transmitted data volume, and connection patterns played important roles in the model's predictions.

### Class-Specific SHAP Analysis

SHAP summary plots were also generated for two classes:

**Normal Traffic**

![SHAP Summary Plot - Normal](reports/figures/shap_normal.png)

**Exploits Attack**

![SHAP Summary Plot - Exploits](reports/figures/shap_exploits.png)

These visualizations help explain how different features influence the model's predictions for individual classes.

SHAP values explain model behavior and feature contributions; they do not establish causal relationships between network features and cyberattacks.

## 8. Project Structure

```text
explainable-network-intrusion-detection/
│
├── data/
│   └── raw/
│
├── models/
│
├── notebooks/
│   └── 01_dataset_inspection.ipynb
│
├── reports/
│   ├── model_comparison.csv
│   └── figures/
│       ├── shap_normal.png
│       └── shap_exploits.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 9. Installation and Usage

### Requirements

Python 3.12.10

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Dataset Preparation

Download the UNSW-NB15 training and testing datasets from the official source.

Place the following files inside the `data/raw/` directory:

- `UNSW_NB15_training-set.csv`
- `UNSW_NB15_testing-set.csv`
- `UNSW-NB15_features.csv`

### Run the Project

Open the Jupyter Notebook:

`notebooks/01_dataset_inspection.ipynb`

Run the notebook cells sequentially to reproduce the data preparation, model training, evaluation, and SHAP analysis.

## 10. Technologies and Libraries

- Python
- NumPy
- Pandas
- Scikit-learn
- XGBoost
- SHAP
- Matplotlib
- SciPy
- Joblib
- Jupyter Notebook

## 11. Conclusion

This project demonstrates an end-to-end Machine Learning workflow for multi-class network intrusion detection.

It includes data exploration, preprocessing, model development, performance comparison, and explainability analysis.

The experiments demonstrate the importance of evaluating classification models beyond overall accuracy, particularly when dealing with imbalanced cybersecurity datasets.

By integrating SHAP, the project also provides insights into the features influencing the predictions of the selected model.

**The project combines practical Machine Learning implementation with Explainable AI in the field of network security.**