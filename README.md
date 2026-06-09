# AI-based-prediction-on-slope-stability-during-excavation

## Project Overview
Slope stability is a critical concern in excavation and geotechnical engineering. Failure of slopes can lead to landslides, safety risks, and structural damage.

This project applies Machine Learning techniques to predict the **Factor of Safety (FS)** of slopes using geotechnical and slope-related parameters. The objective is to develop an AI-based approach that can assist in assessing slope stability conditions.

---

## Dataset Description
The dataset contains geotechnical and slope parameters used for predicting Factor of Safety.

### Input Features:
- Unit Weight (kN/m³)
- Cohesion (kPa)
- Internal Friction Angle (°)
- Slope Angle (°)
- Slope Height (m)
- Pore Water Pressure Ratio
- Reinforcement Information

### Target Variable:
- Factor of Safety (FS): It represents the stability condition of a slope. Higher FS indicates better stability.

---
## Machine Learning Workflow
The project follows these steps:

1. Data Loading and Understanding
2. Exploratory Data Analysis (EDA)
3. Data Preprocessing
4. Feature Analysis
5. Train-Test Split
6. Model Training
7. Model Evaluation
8. Feature Importance Analysis
9. Prediction of Factor of Safety

---

## Models Implemented
The following regression models were trained and compared:

### 1. Linear Regression
Used as a baseline model to understand linear relationships between input parameters and Factor of Safety.

### 2. Decision Tree Regressor
Used to capture nonlinear relationships between slope parameters.

### 3. Random Forest Regressor
An ensemble learning method combining multiple decision trees to improve prediction performance.

---

## Model Performance

| Model | MAE | MSE | R² Score |
|---|---|---|---|
| Linear Regression | 0.2904 | 0.1154 | 0.7301 |
| Decision Tree | 0.0416 | 0.0064 | 0.9850 |
| Random Forest | 0.0224 | 0.0017 | 0.9960 |

---

## Best Performing Model
The Random Forest Regressor achieved the highest performance with an R² score of approximately **0.996**.
This indicates that the model can accurately predict Factor of Safety based on the given slope parameters.

---

## Feature Importance
Random Forest feature importance analysis showed:

1. Cohesion - Most influential parameter
2. Internal Friction Angle
3. Slope Angle
4. Pore Water Pressure Ratio

The results indicate that soil strength parameters play a major role in slope stability prediction.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

---
