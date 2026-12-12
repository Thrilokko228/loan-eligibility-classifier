# Loan Eligibility Classifier

A static, browser-based **Logistic Regression** demonstration. No Python server, Gradio, Streamlit, API key, or paid compute is required.

## How it works
- The model was trained with scikit-learn LogisticRegression on 1,800 reproducibly generated synthetic records (random seed 21).
- Numeric features are standardized.
- The fitted coefficients and preprocessing statistics are embedded in `index.html`.
- JavaScript calculates the sigmoid probability directly in the visitor's browser. No prediction request leaves the browser.

## Test-set metrics
- Accuracy: 93.89%
- Precision: 84.00%
- Recall: 86.30%
- F1: 85.14%
- ROC-AUC: 97.95%
- Confusion matrix: TN 275, FP 12, FN 10, TP 63

## Run locally
Open `index.html` in any modern browser. No installation or build step is needed.

## Critical limitation
**EDUCATIONAL DEMO ONLY.** Synthetic labels are generated from an artificial formula. This project must never be used to assess real people, approve or reject applications, rank applicants, or make lending decisions. Metrics measure agreement with artificial labels only.

Source: https://github.com/Thrilokko228/loan-eligibility-classifier
