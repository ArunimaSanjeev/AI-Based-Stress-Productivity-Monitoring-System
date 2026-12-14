# StressLens – AI-Based Stress & Productivity Monitoring System

## Overview

StressLens is a full-stack AI system that analyzes human stress using EEG signals and behavioral task data. It combines machine learning models with real-time performance tracking to estimate stress levels and predict the productivity impact in industrial environments.

It is designed for domains such as garment production and cognitive workload monitoring.

## Features

- EEG-based stress prediction using an XGBoost model
- Behavioral task-based stress computation
- Multi-task stress evaluation (4 industrial tasks)
- Productivity prediction using ML models
- Stress-integrated productivity adjustment
- Adaptive recommendation system based on stress level
- Real-time dashboard using React + FastAPI

## Machine Learning Models

| Model | Purpose |
|---|---|
| XGBoost | EEG stress classification |
| Voting Regressor | Garment productivity prediction |
| TabNet Regressor | Other-industry productivity prediction |
| StandardScaler | Feature normalization |

## Tech Stack

- **Frontend:** React.js, Vite, JavaScript
- **Backend:** FastAPI, Python
- **Machine Learning:** Scikit-learn, XGBoost, PyTorch TabNet, NumPy, Pandas

## System Workflow

1. User selects industry and mode (Task / EEG)
2. EEG or task-based metrics are collected
3. Stress is computed using ML + behavioral formulas
4. Productivity is predicted using trained models
5. Stress reduces productivity using coefficient α = 0.4
6. Final recommendations are generated based on the productivity drop

## Key Formulas

- Behavioral stress model (weighted metrics)
- EEG stress classification (XGBoost)
- Final Productivity = Base × (1 − α × Stress)
- Productivity Drop (%) = ((Base − Final) / Base) × 100
- α = 0.4 (stress impact coefficient)

## Project Structure

```
├── backend/
│   ├── main.py
│   ├── models/      # trained models and scalers
│   └── data/        # datasets
├── frontend/        # React + Vite app
├── requirements.txt
├── .gitignore
└── README.md
```

## How to Run

**Backend (FastAPI)**

```bash
pip install -r requirements.txt
cd backend
uvicorn main:app --reload
```

**Frontend (React)**

```bash
cd frontend
npm install
npm run dev
```

## Patent

This work is the subject of Indian patent application **202641086698**, *"System and Method for Stress-Aware Productivity Prediction Using Electroencephalogram-Based Physiological Analysis and Behavioral Performance Evaluation"*.

- **Applicant:** Vellore Institute of Technology
- **Inventors:** Valarmathi B, Nidhi Thomas, Arunima Sanjeev
- **Filed:** 15 Jul 2026 · **Published:** 17 Jul 2026 (journal 29/2026)
- **Status:** Under examination

The system operates in three modes: EEG-based, behavioral task-based, or combined physiological-behavioral stress assessment, and produces a stress-adjusted productivity value with intervention recommendations.

## Use Cases

- Industrial worker stress monitoring
- Productivity optimization systems
- Cognitive load analysis
- Smart factory workforce management
