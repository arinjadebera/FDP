# Flight Delay Prediction System (FDP)

> An end-to-end Machine Learning application for predicting whether a scheduled U.S. domestic flight is likely to arrive 15 minutes or more late.

The Flight Delay Prediction System combines data engineering, exploratory analysis, feature engineering, Machine Learning, model evaluation, SQLite persistence, and an interactive Streamlit interface in one complete production-style project.

The system supports the full workflow from raw BTS on-time performance data through model training and optimization to real-time predictions and prediction-history management.

---

## Overview

Flight delays create operational and passenger-impact challenges across the aviation industry. This project uses historical U.S. domestic flight data to predict whether a flight will arrive at least 15 minutes late.

Rather than focusing only on model training, FDP demonstrates a complete Machine Learning application lifecycle:

- Data acquisition and validation
- Data cleaning and profiling
- Feature engineering and preprocessing
- Train/test evaluation
- Multiple-model comparison
- Hyperparameter optimization
- SQLite-backed prediction history
- Interactive prediction and reporting dashboards

The target variable is `ARR_DEL15`:

| Value | Meaning |
|---:|---|
| `0` | Arrived less than 15 minutes late |
| `1` | Arrived 15 minutes or more late |

---

## Features

### Data Engineering

- Raw dataset validation and profiling
- Cancelled, diverted, and missing-record handling
- Route, schedule, airport, time, and distance feature engineering
- Trainable preprocessing with numeric scaling and categorical encoding
- Modular processed-data and model artifacts

### Machine Learning

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting
- Hyperparameter optimization with checkpoint support
- Accuracy, precision, recall, F1 score, ROC AUC, classification reports, and confusion matrices

### Prediction Application

- Interactive Streamlit prediction interface
- Delay/no-delay classification
- Delay-probability and on-time-probability estimates
- SQLite prediction-history storage
- Model-performance dashboard
- Project and system information pages

---

## System Architecture

```text
BTS Flight Data
      |
      v
Data Validation and Profiling
      |
      v
Cleaning and Feature Engineering
      |
      v
Preprocessing Pipeline
      |
      v
Train/Test Split
      |
      v
Model Training and Optimization
      |
      v
Model Evaluation
      |
      v
Serialized Model and Preprocessor
      |
      v
Streamlit Prediction Interface
      |
      v
SQLite Prediction History
```

For detailed design decisions and implementation notes, see [Engineering Decisions](docs/Engineering_Decisions.md) and the [Project Report](docs/Project_Report.md).

---

## Application Screenshots

### Home

![Flight Delay Prediction home page](docs/images/home.png)

### Prediction

![Flight delay prediction form](docs/images/prediction.png)

### Prediction History

![Prediction history page](docs/images/history.png)

### Model Performance

![Model performance dashboard](docs/images/performance.png)

### About

![About page](docs/images/about.png)

---

## Machine Learning Pipeline

### 1. Data Validation

Checks the source dataset structure and required columns before training begins.

### 2. Data Profiling
The profiling script summarizes dataset shape, types, distributions,
missing values, and target balance. It is available as
`python scripts/profile.py` and is not included in `main.py`.

### 3. Data Cleaning

Removes cancelled and diverted flights and resets the cleaned dataset index.

### 4. Feature Engineering

Creates or derives useful aviation features, including route, schedule, time-of-day, airport, and distance information.

### 5. Preprocessing

Applies appropriate transformations to numeric and categorical features, with sparse preprocessing used to support the feature matrix efficiently.

### 6. Model Training

Trains multiple supervised classification models and compares their performance.

### 7. Hyperparameter Optimization

Searches selected model configurations and stores checkpoint results for reproducible evaluation.

### 8. Model Evaluation

Generates classification metrics and visual diagnostics for model comparison and production selection.

### 9. Prediction and Persistence

Loads the Random Forest model and preprocessing artifact, generates probabilities
and a binary prediction in the Streamlit application, and stores submissions in SQLite.

---

## Technology Stack

### Programming

- Python

### Machine Learning

- Pandas
- NumPy
- Scikit-Learn
- SciPy
- Joblib

### Visualization

- Matplotlib

### Application

- Streamlit

### Database

- SQLite

---

## Project Structure

```text
FDP/
├── app/
│   ├── assets/
│   ├── pages/
│   ├── components.py
│   └── streamlit_app.py
├── app.py
├── data/
│   ├── raw/
│   └── processed/
├── database/
│   └── flight_delay.db
├── docs/
│   ├── Engineering_Decisions.md
│   ├── Project_Report.md
│   ├── architecture.png
│   └── images/
├── models/
├── reports/
├── results/
├── scripts/
│   ├── preprocess.py
│   ├── train.py
│   ├── optimize.py
│   ├── evaluate.py
│   ├── profile.py
│   ├── eda.py
│   └── build_database.py
├── src/
│   ├── analysis/
│   ├── data/
│   ├── database/
│   ├── features/
│   ├── inference/
│   ├── models/
│   └── utils/
├── main.py
├── CHANGELOG.md
├── CONTRIBUTING.md
├── README.md
└── requirements.txt
```

---

## Installation

### Prerequisites

- Python 3.11 or newer
- pip

### Clone the Repository

```bash
git clone https://github.com/kamalisribera-pixel/Flight-Delay-Prediction.git
cd Flight-Delay-Prediction
```

### Create a Virtual Environment

#### Windows

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

#### macOS/Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

---

## Usage

### Run the Complete Pipeline

```bash
python main.py
```

This runs preprocessing, model training, hyperparameter optimization, evaluation, and database setup in sequence.

### Run Individual Pipeline Stages

```bash
python scripts/preprocess.py
python scripts/train.py
python scripts/optimize.py
python scripts/evaluate.py
python scripts/build_database.py
```

### Launch the Streamlit Application

```bash
streamlit run app.py
```

Open the local URL printed by Streamlit, usually `http://localhost:8501`.

---

## Dataset

The project is designed for U.S. domestic flight data from the [Bureau of Transportation Statistics On-Time Performance dataset](https://www.transtats.bts.gov/DL_SelectFields.aspx?gnoyr_VQ=FGJ&QO_fu146_anzr=b0-gvzr).

Place the source flight dataset in `data/raw/` and run the preprocessing pipeline before training.

Before using the system for a new dataset period:

- Verify that required BTS columns are present.
- Confirm column names and target encoding.
- Inspect missing-value and cancellation patterns.
- Re-run preprocessing and model evaluation.
- Replace stale serialized artifacts.

The source filename expected by the preprocessing and database scripts is
`data/raw/T_ONTIME_REPORTING.csv`.

---

## Generated Outputs

- Preprocessed data: `data/processed/`
- Trained models: `models/`
- Optimization checkpoints: `results/`
- Evaluation metrics and confusion matrices: `results/`
- Prediction history database: `database/flight_delay.db`
- Profiling and exploratory analysis artifacts: `reports/`

No environment variables are required for the current application.

---

## Model Evaluation

The application compares multiple classifiers using held-out test data. The evaluation workflow reports:

- Accuracy
- Precision
- Recall
- F1 score
- ROC AUC
- Classification report
- Confusion matrix

Model selection should consider both aggregate metrics and the cost of false positives versus false negatives. In an operational setting, missed delayed flights may be more costly than a false alert.

The saved test metrics provide the following snapshot:

| Model | Accuracy | Precision | Recall | F1 | ROC AUC |
|---|---:|---:|---:|---:|---:|
| Random Forest | 77.66% | 42.99% | 23.07% | 30.02% | 57.52% |
| Decision Tree | 75.10% | 40.32% | 41.31% | 40.81% | 62.63% |
| Logistic Regression | 61.25% | 29.12% | 60.31% | 39.28% | 60.91% |
| Gradient Boosting | 79.93% | 69.45% | 6.11% | 11.24% | 52.70% |

Random Forest is the model loaded by the prediction page. These metrics do not
establish it as the best model for every operational objective.

---

## Engineering Considerations

- Predictions should not be treated as operational guarantees.
- Historical air traffic patterns may not generalize across seasons, airports, or carriers.
- Avoid features that leak arrival outcomes or are unavailable before departure.
- Refit models periodically as schedules, operations, and airport conditions change.
- Evaluate performance by airport, carrier, route, season, and delay severity.
- Preserve preprocessing logic with the trained model to avoid training/inference mismatch.

---

## Testing

A dedicated automated test suite is not currently included.

Before deployment, manually verify preprocessing, model serialization,
database initialization, prediction inputs, and all Streamlit pages.

---

## Future Improvements

- Automated unit and integration testing
- Weather, airport congestion, and live operational data
- REST API support with FastAPI
- Docker and cloud deployment
- Model explainability with SHAP
- Calibration and probability analysis
- Comparison with XGBoost, LightGBM, and CatBoost
- Drift monitoring and scheduled retraining
- Deployment-time model and data validation

---

## Author

**Arin Jade Bera**

Machine Learning • Data Engineering • Software Engineering • Aviation Analytics

---

## Data Source

- U.S. Bureau of Transportation Statistics
- BTS On-Time Performance Data
#
