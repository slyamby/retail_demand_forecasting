# Retail Demand Forecasting Platform

## Overview
This project is an end-to-end retail analytics platform that ingests raw sales data, transforms it into analytics-ready tables, forecasts product demand, exposes predictions through an API, powers an interactive dashboard, and automates executive reporting.

## Business Problem
Retail teams need accurate demand forecasts to reduce stockouts, improve inventory planning, and understand performance across stores and product families.

## Objectives
- Build a robust ETL pipeline for retail sales data
- Model the data in SQL for analytics and reporting
- Engineer forecasting features
- Train baseline and advanced forecasting models
- Serve predictions through FastAPI
- Build an interactive Streamlit dashboard
- Automate HTML/PDF business reports

## Tech Stack
- Python
- Pandas / NumPy
- PostgreSQL
- SQLAlchemy
- Scikit-learn / XGBoost
- FastAPI
- Streamlit
- Plotly / Matplotlib
- Jinja2 / WeasyPrint or ReportLab

## Architecture
Raw CSV → ETL Pipeline → PostgreSQL → Feature Engineering → ML Models → API → Dashboard → Automated Reports

## Key Features
- Daily sales forecasting
- Store and product family analysis
- Forecast vs actual tracking
- Promotion impact analysis
- Executive-ready report generation

## Project Structure
[include folder tree]

## Example API Endpoints
- `/health`
- `/sales/summary`
- `/forecast`
- `/model/metrics`
- `/report/latest`

## Results
- Built a reusable data pipeline for retail demand forecasting
- Compared baseline and boosted-tree forecasting performance
- Delivered analytics through dashboard, API, and auto-generated reports

## How to Run
```bash
pip install -r requirements.txt
python -m src.etl.run_etl
python -m src.modeling.train_xgboost
uvicorn src.api.app:app --reload
streamlit run src/dashboard/app.py
python -m src.reporting.generate_report
<img width="451" height="688" alt="image" src="https://github.com/user-attachments/assets/1144b581-f93e-4de7-89db-d2bf8ccea7f1" />

