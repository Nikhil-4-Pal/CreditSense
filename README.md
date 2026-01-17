# CreditSense

# 💳 CreditSense AI: Advanced Credit Risk Scoring & Behavioral Analytics

![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen)
![Python Version](https://img.shields.io/badge/Python-3.12-blue)
![Spark](https://img.shields.io/badge/Framework-PySpark-orange)
![ML](https://img.shields.io/badge/ML-Logistic%20Regression%20%7C%20XGBoost-red)

## 📌 Project Overview
**CreditSense AI** is a sophisticated credit risk assessment platform that utilizes behavioral data, financial history, and spending clusters to predict customer delinquency. Unlike traditional models that rely solely on credit bureau scores, CreditSense AI analyzes **transactional entropy** and **spending trajectories** to identify high-risk profiles before they default.

The project demonstrates a dual-architecture approach: 
1.  **Standard Pipeline:** Optimized for speed and interpretability using Pandas and Scikit-learn.
2.  **Scalable Pipeline:** Re-engineered using **PySpark** to handle massive transactional datasets across distributed clusters.



## 🚀 Key Features & Deliverables
* **Behavioral Feature Engineering:** Advanced metrics including Income Volatility, Spending Entropy (diversity of merchant categories), and Repayment Pattern Scores.
* **Unsupervised Segmentation:** K-Means clustering to group customers by behavioral profiles, adding a layer of risk granularity.
* **Model Showdown:** Comparative performance testing of Logistic Regression, Random Forest, and XGBoost.
* **Explainable AI (XAI):** Integration of **SHAP values** to provide transparent, feature-level explanations for every risk score.
* **Dynamic Decisioning:** A "Wow Factor" module that recommends credit limit adjustments (Increase/Decrease/Freeze) based on real-time risk probability.

## 🛠️ Tech Stack
* **Languages:** Python (Pandas, NumPy, Scikit-learn)
* **Big Data:** PySpark (Spark SQL, MLlib)
* **Models:** Logistic Regression, XGBoost, Random Forest, K-Means Clustering
* **Explainability:** SHAP
* **Visualization:** Matplotlib, Seaborn, Plotly

## 📊 Model Performance Highlights
Based on the latest run, **Logistic Regression** provided the most stable performance for credit decisioning:

| Model | AUC Score | Precision (Default) | Recall (Default) | F1-Score |
| :--- | :--- | :--- | :--- | :--- |
| **Logistic Regression** | **0.9787** | **0.85** | 0.76 | **0.80** |
| Random Forest | 0.9715 | 0.82 | 0.69 | 0.75 |
| XGBoost | 0.9702 | 0.79 | **0.78** | 0.78 |



## 🌟 Advanced Modules (The "Wow Factor")
### 📈 Behavioral Trajectory Visualization
The system tracks a 12-month rolling window of customer spending. It visualizes the "Trajectory of Default," showing how spending patterns become erratic or spike significantly relative to income in the months leading up to a delinquency event.

### ⚖️ Automated Credit Limit Engine
Integrates model outputs directly into business operations by recommending limit adjustments:
- **P(Default) < 10%:** Recommend 15% Limit Increase.
- **P(Default) > 40%:** Flag for manual review / 20% Limit Reduction.
- **P(Default) > 70%:** Immediate account freeze recommendation.

## 📁 Project Structure
```text
├── notebooks/
│   ├── CreditSense_AI_Analysis.ipynb    # EDA, Feature Engineering & SHAP
│   └── CreditSense_AI_PySpark_Scale.ipynb # Scaling to Big Data with Spark
├── data/
│   └── synthetic_transactions.csv        # Simulated transactional data
├── visuals/
│   ├── shap_summary.png                  # Model interpretation plots
│   └── spending_trajectory.png           # Behavioral trend analysis
└── README.md
