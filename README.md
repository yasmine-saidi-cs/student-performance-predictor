# Student Performance Predictor

A Machine Learning project that predicts students' exam scores using academic and personal factors.

## Project Overview

This project explores student performance data and develops regression models to predict exam scores.

The project includes:
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Handling missing values
- Categorical encoding and numerical scaling
- Machine Learning model training
- Model evaluation and comparison
- Feature importance analysis

## Models Used

Three regression models were trained and evaluated:

1. Linear Regression
2. Random Forest Regressor
3. Tuned Random Forest Regressor

## Final Model Performance

The Linear Regression model achieved the best overall performance.

| Metric | Result |
|---|---:|
| MAE | 0.4524 |
| RMSE | 1.8044 |
| R² Score | 0.7696 |

## Feature Importance

The Random Forest analysis identified the following leading features:

1. Attendance
2. Hours Studied
3. Previous Scores

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Google Colab

## Repository Files

- `student_performance_predictor (1).ipynb` — Project notebook.
- `student_performance_model.pkl` — Trained Linear Regression pipeline.

## Future Improvements

- Experiment with additional algorithms.
- Improve model evaluation.
- Investigate prediction errors.
- Test the model on additional datasets.

## Author

Yasmine Saidi

Aspiring Computer Science Student | Machine Learning & AI Enthusiast
