# Task 4: Sales Prediction Using Python

## Objective
Build a Machine Learning model to predict product sales based on advertising expenditure across TV, Radio, and Newspaper channels.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Dataset
Advertising Sales Dataset

- Total Records: 200
- Input Features: TV, Radio, Newspaper
- Target Variable: Sales

## Project Workflow
1. Data loading and exploration
2. Exploratory Data Analysis (EDA)
3. Missing value handling
4. Correlation analysis and visualization
5. Feature and target separation
6. Train-test splitting
7. Training five regression models
8. Model evaluation and comparison
9. Actual vs. predicted sales comparison
10. New campaign sales prediction
11. Feature importance analysis

## Machine Learning Models
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- K-Nearest Neighbors Regressor
- Support Vector Regression

## Model Performance

| Model | R² Score |
|---|---:|
| Random Forest | 95.31% |
| Linear Regression | 90.61% |
| K-Nearest Neighbors | 90.13% |
| Decision Tree | 89.03% |
| Support Vector Regression | 85.71% |

## Best Model
Random Forest Regressor

- R² Score: 95.31%
- MAE: 0.9223
- RMSE: 1.2038

## Feature Importance
- TV: 84.54%
- Radio: 13.66%
- Newspaper: 1.80%

TV advertising was the most influential feature in the trained Random Forest model.

## Sample Prediction
For a new advertising campaign:

- TV: 200
- Radio: 35
- Newspaper: 40

Predicted Sales: 19.06

## Conclusion
This project demonstrates how Machine Learning can be used to predict sales based on advertising expenditure. Random Forest achieved the best performance among the five evaluated regression models.

## Project Status
**Completed**

## Notebook
[Sales_Prediction_Using_Python.ipynb](Sales_Prediction_Using_Python.ipynb)
