# Spam Detector API

A REST API that serves a spam classifier (Bag of Words + Naive Bayes, trained on 5,572 SMS messages) built with FastAPI.

## Endpoints
| Method | Path | What it does |
|---|---|---|
| GET | / | Health check |
| POST | /predict | Classify one message |
| POST | /predict-batch | Classify up to 50 messages in one request |
| GET | /docs | Automatic interactive documentation |

## Example
```python
import requests
r = requests.post("http://127.0.0.1:8000/predict",
                  json={"text": "Congratulations! You won a free prize, call now to claim"})
print(r.json())
```
Response:
```json
{"label": "spam", "spam_probability": 1.0}
```

## Input validation (Pydantic)
- Text must be 1 to 1000 characters, and a batch holds 1 to 50 texts
- Invalid input (empty text, wrong type, oversized batch) returns HTTP 422 with a clear error and never reaches the model
- The model is loaded once when the server starts, not on every request

## What I learned
- An app is for humans, an API is for other programs: JSON in, JSON out
- Validation at the edge protects the model from bad input
- Scoring many messages in one call is faster than many separate calls
- The probabilities are overconfident (Naive Bayes), and 1.0 is a rounded value, so I treat them as strength of evidence, not certainty

## Limitations
- Runs locally only for now (Docker deployment is next)
- No authentication or rate limiting
- Bag of Words cannot understand meaning, so casual-sounding spam can slip through (12 of 149 spam messages were missed in my test set)

## Run locally
1. pip install -r requirements.txt
2. uvicorn main:app --reload
3. Open http://127.0.0.1:8000/docs

## Tools
Python, FastAPI, Uvicorn, Pydantic, scikit-learn, joblib
