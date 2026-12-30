# House Price Prediction Using Voting Regression

A machine learning project built in Jupyter Notebook (`House_Price_Voting_Regression.ipynb`) that predicts residential property prices using an ensemble **Voting Regressor**. By combining predictions from multiple diverse regression algorithms, the model improves overall predictive accuracy and reduces variance compared to individual estimators.

---

## 📋 Table of Contents
- [Overview](#overview)
- [Model Architecture](#model-architecture)
- [Dataset](#dataset)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Workflow & Methodology](#workflow--methodology)
- [Evaluation Metrics](#evaluation-metrics)
- [License](#license)

---

## 🔍 Overview
Housing price prediction requires capturing both linear trends and complex non-linear interactions across property attributes (such as square footage, location, and overall quality). This project implements `VotingRegressor` from `scikit-learn` to aggregate the outputs of multiple base regressors into a single, more reliable price prediction.

---

## 🧠 Model Architecture
The `VotingRegressor` ensemble combines multiple base regression models (e.g., Linear/Ridge Regression, Decision Tree/Random Forest, Gradient Boosting/XGBoost):

> **How it works:** Each base regressor is trained independently on the preprocessed training set. During inference, the Voting Regressor computes the average (or weighted average) of all individual model predictions to produce the final house price estimate.

---

## 📊 Dataset
- **Target Variable:** House Sale Price
- **Features:** Property attributes including living area, lot size, construction year, quality ratings, and neighborhood characteristics.
*(Note: Update this section with the exact dataset name or link—e.g., Kaggle House Prices / Ames Housing / California Housing—if loaded externally or via URL in the notebook.)*

---

## 📁 Repository Structure
```text
House_Price_Voting_Regression/
├── House_Price_Voting_Regression.ipynb   # Complete data preprocessing, model training, and evaluation notebook
└── README.md                             # Project documentation
```

---

## 🚀 Getting Started

### Option 1: Run in Google Colab
1. Open [Google Colab](https://google.com).
2. Select **File > Open notebook > GitHub**.
3. Paste the repository URL:
   ```text
   https://github.com/chandanachatterjee056-collab/House_Price_Voting_Regression
   ```
4. Open `House_Price_Voting_Regression.ipynb` and click **Runtime > Run all**.

### Option 2: Run Locally
1. **Clone the repository:**
   ```bash
   git clone https://github.com/chandanachatterjee056-collab/House_Price_Voting_Regression.git
   cd House_Price_Voting_Regression
   ```

2. **Install required libraries:**
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn xgboost jupyter
   ```

3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook House_Price_Voting_Regression.ipynb
   ```

---

## ⚙️ Workflow & Methodology
1. **Data Loading & Exploration (EDA):** Inspecting data types, summary statistics, distributions, and feature correlations.
2. **Data Preprocessing:** Handling missing values, encoding categorical variables, and scaling numerical features where required.
3. **Train-Test Split:** Splitting the dataset into training and testing subsets for unbiased evaluation.
4. **Base Model Training:** Fitting individual regression models on the training data.
5. **Ensemble Modeling:** Combining the base models using `VotingRegressor` and comparing ensemble performance against individual regressors.
6. **Model Evaluation:** Assessing predictions on the test set using standard regression metrics.

---

## 📈 Evaluation Metrics
Model performance is evaluated using:
- **RMSE (Root Mean Squared Error):** Measures the standard deviation of prediction errors.
- **MAE (Mean Absolute Error):** Measures average absolute prediction error.
- **$R^2$ Score (Coefficient of Determination):** Represents the proportion of variance in house prices explained by the model.

| Model | RMSE | MAE | $R^2$ Score |
| :--- | :---: | :---: | :---: |
| Base Model 1 | `0.00` | `0.00` | `0.00` |
| Base Model 2 | `0.00` | `0.00` | `0.00` |
| Base Model 3 | `0.00` | `0.00` | `0.00` |
| **Voting Regressor (Ensemble)** | **`0.00`** | **`0.00`** | **`0.00`** |

*(Replace the placeholder rows and values above with the exact base models and metric outputs from your notebook.)*

---

## 📄 License
This project is open-source and available under the [MIT License](https://opensource.org).
