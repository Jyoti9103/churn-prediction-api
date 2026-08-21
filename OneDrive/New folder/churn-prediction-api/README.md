# End-to-End Churn Prediction ML REST API

Predictive machine learning pipeline and REST API built with FastAPI to predict customer churn risk using customer behavioral metrics.

## Project Features
- Machine Learning Pipeline using Scikit-Learn & Imbalanced-Learn (SMOTE).
- High-performance REST API built using FastAPI.
- Real-time probability outputs and retention risk indicators.

## How to Run
1. Install dependencies: `pip install -r requirements.txt`
2. Train model: `python train.py`
3. Start API server: `uvicorn main:app --reload`
