# ChurnGaurd — Customer Churn Prediction & Risk Analysis

A Flask web application that estimates customer churn risk from service, contract and billing attributes. The model is a scikit-learn Logistic Regression pipeline trained on the IBM Telco Customer Churn dataset.

The application returns a churn probability, a threshold-based risk category and a prediction label. It also exposes the saved evaluation metrics for inspection.

## Application

### Dashboard
![ChurnGaurd dashboard](./static/screenshots/homepage.png)

### Prediction result
![ChurnGaurd prediction result](./static/screenshots/prediction.png)

## Model and dataset

- Dataset: IBM Telco Customer Churn
- Records after cleaning: 7,032
- Training records: 5,625
- Test records: 1,407
- Target: churn label
- Model: Logistic Regression with class weighting
- Evaluation: stratified 80/20 train/test split

The preprocessing pipeline converts total charges to numeric values, one-hot encodes categorical columns and standardizes numerical columns using a scikit-learn ColumnTransformer/Pipeline.

### Measured evaluation

Values below are read from the committed `model/metrics.json` artifact:

| Metric | Result |
|---|---:|
| Accuracy | 0.7306 |
| Precision | 0.4958 |
| Recall | 0.7861 |
| F1 score | 0.6081 |
| ROC-AUC | 0.8425 |

The model favours recall over precision at the saved decision threshold. That means it identifies a larger share of churners but also produces false positives. A churn score is a prioritization signal, not a guarantee that a customer will leave.

## Prediction flow

```text
Customer profile form
        |
        v
POST /predict
        |
        v
Flask application
        |
        v
Saved preprocessing + Logistic Regression pipeline
        |
        v
predict_proba()
        |
        +--> Churn probability
        +--> Risk band
        +--> Prediction label
        |
        v
Browser result and risk visualization
```

## API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Serve the application |
| GET | `/metrics` | Return saved evaluation metrics |
| POST | `/predict` | Return churn prediction for a customer profile |

## Stack

- Python
- Flask
- scikit-learn
- Pandas and NumPy
- Joblib
- HTML, CSS and JavaScript

## Run locally

### Requirements

- Python version compatible with the pinned dependencies
- pip

```bash
git clone https://github.com/AzmatSiddiqui18/ChurnGaurd.git
cd ChurnGaurd
python -m venv .venv
```

Activate the environment:

```powershell
.venv\Scripts\Activate.ps1
```

Or on Linux/macOS:

```bash
source .venv/bin/activate
```

Install and run:

```bash
pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000`.

## Retrain the model

```bash
python train_model.py
```

The training script loads and cleans the dataset, fits the preprocessing/model pipeline, evaluates it on a held-out test set and writes the trained artifact and metrics.

## Repository map

```text
.
├── app.py
├── train_model.py
├── requirements.txt
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── model/
│   ├── churn_model.joblib
│   └── metrics.json
├── templates/
│   └── index.html
└── static/
    ├── style.css
    ├── script.js
    └── screenshots/
```

## Engineering notes

- Preprocessing is packaged with the model so inference applies the same transformations as training.
- The held-out evaluation metrics are stored as an artifact and should be regenerated after model or data changes.
- Threshold selection affects precision/recall trade-offs and should be chosen against the business cost of missed churners versus unnecessary retention outreach.
- The dataset is a public benchmark dataset; performance on it does not establish performance on a real company's customer base.
