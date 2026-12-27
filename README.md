# Credit Ledger

Credit Ledger is a FastAPI application for consumer loan risk assessment. It serves a browser-based underwriting interface and exposes a `/predict` endpoint backed by a serialized machine-learning model.

## Features

- Web interface for entering applicant and loan details
- FastAPI prediction endpoint
- Default probability, decision threshold, and risk result
- Automatic loan-to-income ratio calculation
- API status check and prediction gauge

## Project structure

```text
.
|-- main.py
|-- credit_risk_model.pkl
|-- best_threshold.pkl
|-- credit_risk_dataset.csv
|-- render.yaml
`-- static/
    |-- index.html
    |-- script.js
    `-- style.css
```

## Requirements

- Python 3.11
- FastAPI
- Uvicorn
- Pandas
- Joblib
- scikit-learn 1.6.1
- XGBoost
- SciPy

The saved model was created with scikit-learn 1.6.1. Using that version is recommended to avoid serialized-model compatibility issues.

## Local setup

Using an existing virtual environment (as in this project):

```powershell
.\Scripts\Activate.ps1
python -m pip install fastapi uvicorn pandas joblib "scikit-learn==1.6.1" xgboost scipy
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000).

The interactive API documentation is available at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).

If activation is unavailable or the environment is already activated, run:

```powershell
.\Scripts\python.exe -m uvicorn main:app --host 127.0.0.1 --port 8000
```

## API

### `POST /predict`

Example request:

```json
{
  "person_age": 30,
  "person_income": 50000,
  "person_home_ownership": "RENT",
  "person_emp_length": 5,
  "loan_intent": "PERSONAL",
  "loan_grade": "B",
  "loan_amnt": 10000,
  "loan_int_rate": 12.0,
  "loan_percent_income": 0.2,
  "cb_person_default_on_file": "N",
  "cb_person_cred_hist_length": 5
}
```

Example response shape:

```json
{
  "default_probability": 0.020074114518576294,
  "default_prediction": 0,
  "threshold": 0.9996131062507629,
  "Result": "Low Risk"
}
```

The response probability and threshold are returned as JSON-compatible Python values.

## Deployment

[render.yaml](render.yaml) defines a Render web service and expects a `requirements.txt` file containing the runtime dependencies. If deploying to Render or another platform:

1. Add `requirements.txt` to the project root.
2. Pin compatible versions, including `scikit-learn==1.6.1`.
3. Ensure `main.py`, both model files, and `static/` are included in the deployment.

## Model compatibility note

Loading older serialized XGBoost/scikit-learn artifacts can produce version warnings or errors. Re-exporting/retraining the model with the deployment environment's versions is recommended for a stable production setup.
