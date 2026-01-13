# ChurnShield — Customer Churn Prediction with Explainability

ChurnShield is a machine learning project focused on predicting customer churn while
providing **clear, explainable insights** that help businesses make informed decisions.

This project emphasizes **business impact and model interpretability**, not just accuracy.

---

## Why this project exists

In many organizations, churn models fail because:
- Predictions are hard to explain to stakeholders
- Business teams don’t trust black-box models
- Thresholds are chosen without cost awareness

ChurnShield addresses these issues by combining
**predictive modeling + explainability + decision logic**.

---

## What this project does

- Predicts customer churn using supervised ML
- Performs feature engineering on customer behavior data
- Evaluates models using business-relevant metrics
- Explains predictions using SHAP values
- Connects model outputs to business decisions

---

## High-level approach

1. **Data preparation**
   - Clean and preprocess customer data
   - Handle categorical and numerical features

2. **Feature engineering**
   - Tenure-based features
   - Usage and engagement signals
   - Plan-level and behavioral indicators

3. **Model training**
   - Baseline and advanced classifiers
   - Cross-validation and performance comparison

4. **Model evaluation**
   - Precision, recall, F1-score
   - Cost-aware threshold selection

5. **Explainability**
   - SHAP values to interpret feature influence
   - Global and per-user explanations

---

## Tech stack

- Python
- Pandas / NumPy
- scikit-learn
- SHAP
- Matplotlib / Seaborn

---

## Business impact focus

Instead of optimizing only for accuracy, this project:
- Balances false positives vs false negatives
- Aligns prediction thresholds with retention costs
- Produces explanations usable by non-technical teams

This makes the model **actionable**, not just predictive.

---

## How to run locally

```bash
# Create virtual environment
python -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Train model
python train.py
