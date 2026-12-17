# Credit Ledger

Credit Ledger is a web-based credit risk assessment application built with FastAPI and a machine learning model. It provides a browser form for entering loan application details and returns the estimated probability of default, the model decision threshold, and a Low Risk or High Risk verdict.

## Features

- FastAPI backend with a `/predict` endpoint
- Static responsive web interface
- Pre-trained credit risk classification model
- Automatic loan-to-income ratio calculation
- Configurable model decision threshold
- Ready for deployment on Render

## Project Structure

```text
.
├── main.py                    # FastAPI application and prediction API
├── static/
│   ├── index.html             # Application interface
│   ├── script.js              # Form handling and API requests
│   └── style.css              # Interface styles
├── credit_risk_model.pkl      # Trained machine learning model
├── best_threshold.pkl         # Optimized classification threshold
├── credit_risk_dataset.csv    # Training/dataset file
├── Credit_Risk.ipynb          # Model development notebook
├── requirements.txt           # Python dependencies
└── render.yaml                # Render deployment configuration
```

## Local Setup

### 1. Create and activate a virtual environment

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 2. Install dependencies

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Start the application

```powershell
uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

Open <http://127.0.0.1:8000> in a browser.

## API

The interactive API documentation is available at:

- Swagger UI: <http://127.0.0.1:8000/docs>
- OpenAPI schema: <http://127.0.0.1:8000/openapi.json>

### Prediction Endpoint

`POST /predict`

```json
{
  "person_age": 30,
  "person_income": 600000,
  "person_home_ownership": "RENT",
  "person_emp_length": 5,
  "loan_intent": "PERSONAL",
  "loan_grade": "A",
  "loan_amnt": 100000,
  "loan_int_rate": 11.5,
  "loan_percent_income": 0.17,
  "cb_person_default_on_file": "N",
  "cb_person_cred_hist_length": 6
}
```

Example response:

```json
{
  "default_probability": 0.18,
  "default_prediction": 0,
  "threshold": 0.5,
  "Result": "Low Risk"
}
```

An application is classified as `High Risk` when its default probability is greater than or equal to the saved threshold; otherwise, it is classified as `Low Risk`.

## Deployment

The included `render.yaml` deploys the service as a Python web application.

```yaml
buildCommand: pip install -r requirements.txt
startCommand: uvicorn main:app --host 0.0.0.0 --port $PORT
```

In Render, create a new Blueprint or Web Service from this repository. The service will serve both the API and the web interface.

## Important Note

This application is intended for educational and demonstration purposes. Its predictions are model estimates and must not be used as the sole basis for real lending decisions.
