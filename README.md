# Telecom Customer Churn

Exploratory data analysis and a simple modeling workflow for the Telco Customer Churn dataset. The goal is to understand churn drivers and generate churn predictions for new customers.

## Project Structure
- `EDA.ipynb`: Exploratory Data Analysis (target distribution, drivers, correlations, visuals)
- `Model_Used.ipynb`: Preprocessing + model inference to produce predictions
- `WA_Fn-UseC_-Telco-Customer-Churn.csv`: Source dataset
- `new_customers_for_prediction.csv`: Input for batch prediction
- `churn_predictions_output.csv`: Model output (ignored by Git)
- `telco_churn_for_dashboard.csv`: Derived output (ignored by Git)

## Setup
- Python 3.9+
- Recommended packages:
  - pandas, numpy, scikit-learn, seaborn, matplotlib
  - xgboost (if the model uses it), joblib
  - jupyter or VS Code + Jupyter extension

Example install:
```bash
pip install pandas numpy scikit-learn seaborn matplotlib xgboost joblib jupyter
```

## Usage
1) Open notebooks in Jupyter or VS Code and run top-to-bottom.
2) EDA: review data quality, churn distribution, and key drivers in `EDA.ipynb`.
3) Model: run `Model_Used.ipynb` to generate predictions:
   - Reads `new_customers_for_prediction.csv`
   - Writes `churn_predictions_output.csv` and/or `telco_churn_for_dashboard.csv`

## Reproducibility & Publishing
- Notebooks are configured to use consistent plotting styles.
- Before publishing, consider clearing notebook outputs for cleaner diffs:
```bash
jupyter nbconvert --ClearOutputPreprocessor.enabled=True --inplace EDA.ipynb
jupyter nbconvert --ClearOutputPreprocessor.enabled=True --inplace Model_Used.ipynb
```
- To export EDA to HTML:
```bash
jupyter nbconvert --to html EDA.ipynb --output EDA_published.html
```

## Data & Models
- Keep the original dataset tracked in Git for transparency.
- Large or binary artifacts (trained models) are better tracked with Git LFS. If you plan to commit model files (e.g., `.pkl`, `.joblib`), consider:
```bash
git lfs install
git lfs track "*.pkl" "*.joblib"
```

## Notes
- Avoid data leakage when engineering features.
- Treat insights as correlational (not causal) unless validated with proper experimentation.
