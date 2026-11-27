<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:f59e0b&height=200&section=header&text=House%20Price%20Prediction&fontSize=46&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Machine%20learning%20regression%20with%20a%20Streamlit%20web%20app&descAlignY=60" alt="House Price Prediction banner" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Poppins&size=22&duration=2600&pause=1000&color=F59E0B&center=true&vCenter=true&width=780&lines=Predict+a+House+Sale+Price+in+Seconds;Linear+Regression%2C+Random+Forest+and+XGBoost+Compared;80+Features+Handled+by+One+Scikit-learn+Pipeline;An+Interactive+Streamlit+App" alt="Typing animation: predict a house sale price; three models compared; 80 features in one pipeline; interactive Streamlit app" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-0f172a?style=for-the-badge&logo=python&logoColor=f59e0b" alt="Python 3.12" />
  <img src="https://img.shields.io/badge/scikit--learn-0f172a?style=for-the-badge&logo=scikitlearn&logoColor=f59e0b" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/XGBoost-0f172a?style=for-the-badge&logoColor=f59e0b" alt="XGBoost" />
  <img src="https://img.shields.io/badge/pandas-0f172a?style=for-the-badge&logo=pandas&logoColor=f59e0b" alt="pandas" />
  <img src="https://img.shields.io/badge/Streamlit-0f172a?style=for-the-badge&logo=streamlit&logoColor=f59e0b" alt="Streamlit" />
</p>

<p align="center">
  <a href="#overview">Overview</a> &bull;
  <a href="#results">Results</a> &bull;
  <a href="#the-web-app">Web App</a> &bull;
  <a href="#ml-pipeline">Pipeline</a> &bull;
  <a href="#dataset">Dataset</a> &bull;
  <a href="#getting-started">Getting Started</a> &bull;
  <a href="#project-structure">Structure</a> &bull;
  <a href="#limitations">Limitations</a>
</p>

---

## Overview

**House Price Prediction System** is an end-to-end regression project that estimates the sale price of a house from its characteristics. It trains and compares three models on a housing dataset of 1,460 homes and serves the best one through an interactive **Streamlit** app.

The project covers:

1. Loading the data and handling missing values
2. Exploratory data analysis (in the notebook)
3. A single scikit-learn **pipeline** that imputes, encodes and models in one object
4. Training and comparing **Linear Regression, Random Forest and XGBoost**
5. Saving the best model and using it in a web app for live predictions

---

## Results

All three models were trained on an 80/20 split (1,168 training houses, 292 test houses, `random_state=42`). The best model is picked automatically by **R² score**, and **XGBoost** came out on top.

| Model | MAE (USD) | RMSE (USD) | R² Score |
|---|:---:|:---:|:---:|
| **XGBoost** 🏆 | **15,428** | **24,756** | **0.9201** |
| Random Forest | 17,494 | 28,481 | 0.8942 |
| Linear Regression | 20,460 | 31,281 | 0.8724 |

<sub>Results of running <code>train_model.py</code> on the included dataset. Exact values can shift slightly with different library versions. The notebook uses a different XGBoost setting (300 trees, depth 6) and reports R² = 0.9105 for the same split.</sub>

**What this means:** on houses the model had not seen, XGBoost's predictions are off by about **\$15,400** on average (MAE), and it explains roughly **92%** of the variation in sale prices.

---

## The Web App

The Streamlit app (`Streamlit_App/app.py`) loads the saved model and returns a predicted price when you press **Predict House Price**. You describe a house with ten inputs:

| Left column | Right column |
|---|---|
| Overall Quality (slider, 1–10) | Year Built |
| Ground Living Area (sq ft) | Full Bathrooms (slider, 0–4) |
| Garage Capacity (slider, 0–5) | Bedrooms (slider, 1–8) |
| Garage Area | Lot Area |
| Basement Area | 1st Floor Area |

The model was trained on 80 features. The other features that the form does not ask for are filled with fixed, typical default values (for example a single-story house in the `NAmes` neighbourhood with normal condition), so the result is an **estimate for a typical house with your chosen specifications**.

---

## ML Pipeline

```mermaid
flowchart LR
    A[("Dataset/<br/>train.csv")] --> B["Split features<br/>and SalePrice"]
    B --> C["Preprocessor<br/>median fill and one-hot encoding"]
    C --> D["Train 3 regressors<br/>Linear, Random Forest, XGBoost"]
    D --> E["Evaluate on test set<br/>MAE, MSE, RMSE, R2"]
    E --> F["Pick best by R2"]
    F --> G[("Model/<br/>best_model.pkl")]
    G --> H["Streamlit app<br/>Streamlit_App/app.py"]
```

### Preprocessing

The whole workflow lives inside one scikit-learn `Pipeline`, so the app applies exactly the same preparation as training.

| Column type | Count | Steps |
|---|:---:|---|
| **Numeric** | 37 | Missing values filled with the **median** |
| **Categorical** | 43 | Missing values filled with the **most frequent** value, then **one-hot encoded** (unseen categories are ignored) |

No feature scaling is needed for these models.

### Models

| Model | Configuration (`train_model.py`) |
|---|---|
| **Linear Regression** | Default settings |
| **Random Forest** | 200 trees |
| **XGBoost** | 500 estimators, `learning_rate=0.05`, `max_depth=4`, `subsample=0.8`, `colsample_bytree=0.8` |

**Metrics:** Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE) and R². The best pipeline and its metrics are saved to `Model/`.

---

## Dataset

| | |
|---|---|
| **File** | `Dataset/train.csv` |
| **Size** | 1,460 houses, 81 columns (80 input features plus the target `SalePrice`) |
| **Target** | `SalePrice`, the sale price in US dollars |
| **Format** | Ames Housing data in the layout of Kaggle's *House Prices: Advanced Regression Techniques* competition |

Many columns describe the building and lot (quality, living area, garage, basement, neighbourhood, year built, and more). In the notebook's EDA, the numeric features most correlated with `SalePrice` are:

| Feature | Correlation with SalePrice |
|---|:---:|
| `OverallQual` | 0.79 |
| `GrLivArea` | 0.71 |
| `GarageCars` | 0.64 |
| `GarageArea` | 0.62 |
| `TotalBsmtSF` | 0.61 |
| `1stFlrSF` | 0.61 |

---

## Getting Started

**Requirements:** Python 3.12 (see `runtime.txt`).

### 1. Clone the repository

```bash
git clone https://github.com/sonalpriyanshi529/House-Price-Prediction-System.git
cd House-Price-Prediction-System
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
source venv/bin/activate        # Linux / macOS
venv\Scripts\activate           # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Train the model

```bash
python train_model.py
```

This trains all three models, prints each model's R² and RMSE, and saves the best pipeline to `Model/best_model.pkl` and its metrics to `Model/model_metrics.pkl`.

### 5. Launch the app

```bash
streamlit run Streamlit_App/app.py
```

Open **http://localhost:8501** in your browser.

---

## Notebook

`Notebook/HousePricePrediction.ipynb` is a step-by-step walkthrough written for **Google Colab** (it asks you to upload `train.csv`). It has four sections:

1. **Data preprocessing:** shape, data types, missing values and the preprocessing pipeline
2. **Exploratory data analysis:** summary statistics, the `SalePrice` distribution, a correlation heatmap and charts for the key features
3. **Model building:** the three pipelines and a model comparison table
4. **Evaluation and saving:** actual-versus-predicted and residual plots, sample predictions, and the saved model

---

## Project Structure

```text
House-Price-Prediction-System/
├── Dataset/
│   └── train.csv                    Housing data (1,460 rows, 81 columns)
├── Notebook/
│   └── HousePricePrediction.ipynb   Colab notebook: EDA, models, evaluation
├── Model/
│   ├── best_model.pkl               Saved best pipeline (preprocessing + model)
│   └── model_metrics.pkl            Saved evaluation metrics
├── Streamlit_App/
│   └── app.py                       Streamlit web application
├── train_model.py                   Train, compare and save the models
├── requirements.txt                 Python dependencies
├── runtime.txt                      Python version (3.12)
└── README.md                        This file
```

---

## Tech Stack

| Area | Tools |
|---|---|
| **Language** | Python 3.12 |
| **Machine learning** | scikit-learn (pipelines, imputation, encoding, Linear Regression, Random Forest), XGBoost |
| **Data** | pandas, NumPy |
| **Model storage** | joblib (`.pkl`) |
| **Visualisation (notebook)** | Matplotlib, Seaborn |
| **Web app** | Streamlit |

---

## Troubleshooting

<details>
<summary><b>A pickle or scikit-learn version error when loading the model</b></summary>

The saved `.pkl` was created with different library versions. Regenerate it in your own environment:

```bash
python train_model.py
```

</details>

<details>
<summary><b><code>ModuleNotFoundError: No module named 'xgboost'</code></b></summary>

```bash
pip install -r requirements.txt
```

</details>

---

## Limitations

- The app uses only **10 inputs**. The other features are fixed defaults, so predictions are approximate and will not reflect details such as neighbourhood or house style.
- The model is trained on one dataset of 1,460 houses and a single train/test split, with no hyperparameter search or cross-validation, so scores are indicative.
- Prices come from historical sales data and the app displays them in US dollars. They are **not** a professional valuation.

---

## Author

Built by [sonalpriyanshi529](https://github.com/sonalpriyanshi529).

<p align="center">
  <sub>🏠 From square footage to sale price, powered by scikit-learn and XGBoost</sub>
</p>
