# Credit Card Fraud Detection

## Overview
A machine learning project to detect fraudulent credit card transactions using Logistic Regression, Random Forest, and XGBoost. Demonstrates handling imbalanced datasets, feature scaling, and model evaluation.

---

## Key Features
- Oversampling with SMOTE for class imbalance
- Scaled features (Time and Amount) for better model performance
- Evaluation using Precision, Recall, F1-score, ROC-AUC
- Visual comparison: ROC & Precision-Recall curves
- Model comparison table to identify best-performing algorithm

---

## Dataset
- Source: [Kaggle Credit Card Fraud Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- 284,807 transactions with 31 features (Time, Amount, V1-V28)
- Fraud transactions are ~0.17% of the data

---

## Results (Summary Table)

| Model | Precision (Fraud) | Recall (Fraud) | F1-score (Fraud) | ROC-AUC |
|-------|-----------------|----------------|-----------------|---------|
| Logistic Regression | 0.06 | 0.92 | 0.11 | 0.946 |
| Random Forest | 0.43 | 0.87 | 0.57 | 0.933 |
| XGBoost | 0.63 | 0.88 | 0.73 | 0.938 |

> Best performing model: XGBoost (F1-score 0.73, ROC-AUC 0.938)

---

## Project Structure

credit_card_fraud/
├─ fraud_detection.ipynb   # Portfolio-ready notebook
├─ README.md               # Project summary
├─ requirements.txt        # Python dependencies
└─ images/                 # Optional: plots/screenshots

---

## Run Instructions
1. Clone the repository:
   git clone https://github.com/<your-username>/credit_card_fraud.git
   cd credit_card_fraud
2. Create a virtual environment (optional):
   python -m venv venv
   source venv/bin/activate   # Mac/Linux
   venv\Scripts\activate    # Windows
3. Install dependencies:
   pip install -r requirements.txt
4. Run the notebook:
   jupyter notebook fraud_detection.ipynb
