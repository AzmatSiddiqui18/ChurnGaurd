<div align="center">

<img src="./assets/churngaurd-banner.svg" alt="ChurnGaurd project banner" width="100%"/>

</div>
> **Access note:** this production deployment currently uses Vercel team SSO protection. Visitors outside the team may be asked to sign in.


<div align="center">

[![Live Demo](https://img.shields.io/badge/Production_Deployment-Open-0f766e?style=for-the-badge&logo=vercel)](https://churn-gaurd-psi.vercel.app)

</div>

<div align="center">

# ChurnGaurd

**Customer churn scoring with a Flask interface and a saved scikit-learn pipeline.**

[![Python](https://img.shields.io/badge/Python-3.14_tested-3776AB?logo=python&logoColor=white)](https://python.org/) [![Flask](https://img.shields.io/badge/Flask-App-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/) [![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)

<img src="https://skillicons.dev/icons?i=python,flask,sklearn,html,css,js" alt="Python, Flask, scikit-learn, HTML, CSS and JavaScript" />

</div>

## Screenshots

| Dashboard | Prediction |
|---|---|
| ![Dashboard](./screenshots/dashboard.png) | ![Prediction result](./screenshots/risk-assessment.png) |

Both images were captured from a local run. The prediction uses the form's fictional default profile; no customer records were entered.

## Model

- **Dataset:** IBM Telco Customer Churn
- **Rows after cleaning:** 7,032
- **Model:** class-weighted Logistic Regression
- **Preprocessing:** ColumnTransformer, one-hot encoding and numeric scaling

### Saved evaluation

| Metric | Score |
|---|---:|
| Accuracy | 0.7306 |
| Precision | 0.4958 |
| Recall | 0.7861 |
| F1 | 0.6081 |
| ROC-AUC | 0.8425 |

The saved threshold favours recall over precision, so false positives are expected. A score is a prioritization signal, not a prediction guarantee.

## API

| Method | Route | Purpose |
|---|---|---|
| GET | / | Application |
| GET | /metrics | Evaluation metrics |
| POST | /predict | Churn probability and risk band |

## Run locally

**Tested with Python 3.14.6.**

~~~bash
git clone https://github.com/AzmatSiddiqui18/ChurnGaurd.git
cd ChurnGaurd
python -m venv .venv
~~~

Windows:

~~~powershell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
~~~

Linux/macOS:

~~~bash
source .venv/bin/activate
pip install -r requirements.txt
python app.py
~~~

Open http://127.0.0.1:5000.

## Retrain

~~~bash
python train_model.py
~~~

## Files

~~~text
.
├── app.py
├── train_model.py
├── requirements.txt
├── data/       # IBM Telco churn dataset
├── model/      # Saved pipeline and metrics
├── templates/
└── static/
    └── screenshots/
~~~

**Deployment:** this is a Flask/Python server, not a static Vercel site. Use a Python application host or container platform for the full app.
