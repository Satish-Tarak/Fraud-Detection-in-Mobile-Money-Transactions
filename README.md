# Mobile Money Transaction Fraud Detection

An end-to-end Machine Learning project focused on identifying fraudulent mobile-money transactions using Python and Scikit-learn.

## Project Overview

This project investigates the detection of fraudulent mobile-money transactions using machine learning techniques.

The workflow includes:

- Data cleaning and validation
- Exploratory Data Analysis (EDA)
- Feature engineering
- Data leakage investigation
- Handling class imbalance
- Machine learning model comparison
- Hyperparameter tuning
- Probability calibration
- Threshold optimization
- Model evaluation and error analysis
- Financial impact analysis
- Model monitoring considerations

The selected model is Logistic Regression with balanced class weights and isotonic calibration.

## Dataset Information

The dataset contains 11,142 transactions and 10 columns.

Target variable: `isFraud`

- 0 – Legitimate transaction
- 1 – Fraudulent transaction

The dataset is a curated sample derived from the PaySim synthetic mobile-money simulator.

## Model Performance

Results on the locked test dataset:

| Metric | Result |
|---|---:|
| Precision | 100% |
| Recall | 97.4% |
| Accuracy | 99.73% |

These results apply to the sampled test dataset and should not be interpreted as guaranteed real-world performance.

## Technologies Used

- Python
- NumPy
- Pandas
- SciPy
- Scikit-learn
- Matplotlib
- Joblib
- Jupyter Notebook

## Installation

Install the required libraries:

```bash
pip install -r requirements.txt
```

## How to Run

1. Clone or download this repository.
2. Install the required dependencies.
3. Open the Jupyter Notebook.
4. Keep the CSV dataset in the expected location.
5. Execute the notebook cells sequentially.

## Project Files

- `Fraud_Detection_P4 (1).ipynb` – Main analysis notebook.
- `Fraud_Analysis_Dataset(6)(1).csv` – Dataset.
- `README.md` – Project documentation.
- `requirements.txt` – Dependencies.

## Limitations

- The dataset is synthetic and simulator-derived.
- Fraud patterns may differ from real-world financial fraud.
- The sampled fraud rate is higher than the full simulation's fraud rate.
- External validation using the complete PaySim dataset was not performed.

## Dataset Reference

PaySim – Synthetic Financial Datasets for Fraud Detection:

https://www.kaggle.com/datasets/ealaxi/paysim1

Please verify the original dataset licence before redistributing the CSV.

## Author

Machine Learning and Data Science Project
