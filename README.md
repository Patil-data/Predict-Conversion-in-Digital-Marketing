# Predict-Conversion-in-Digital-Marketing


Analyzed 8,000 customer-level digital marketing campaign records to identify what drives conversion, using statistical testing and machine learning classification.

**Dataset:** [Predict Conversion in Digital Marketing Dataset](https://www.kaggle.com/datasets/rabieelkharoua/predict-conversion-in-digital-marketing-dataset) (Kaggle)

## Key Findings
- Campaign Type significantly affects conversion (chi-square p < 0.001); "Conversion"-type campaigns convert at 93.4% vs ~85.6% for others. Channel choice (Email/PPC/SEO/Referral/Social) shows minimal differentiation.
- Engagement signals (time on site, email clicks/opens, ad spend, CTR) correlate with conversion far more than demographics (age, income are near-zero).
- Random Forest classifier achieves ROC-AUC 0.81 predicting conversion from behavioral features.
- No single feature dominates — conversion is driven by a cluster of engagement signals working together.

## Tools
Python, pandas, scikit-learn, matplotlib, seaborn, scipy