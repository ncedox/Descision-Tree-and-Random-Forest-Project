# House Price Prediction Project (Linear Regression, Decision Tree, Random Forest)

## Project Overview
This project predicts house prices using machine learning models. It explores how different algorithms perform on the same dataset, including Linear Regression, Decision Tree, and Random Forest.

The goal is to compare model performance and understand how different techniques handle real-world data.

---

## Dataset
The dataset contains 500 records with features such as:
- Lot Size
- Number of Bedrooms and Bathrooms
- House Age
- Distance to City Center
- Crime Rate
- Monthly Income
- Energy Efficiency Score
- Noise Level

Target variable:
- House_Price

---

## Models Used

### 1. Linear Regression
- Baseline model
- Captures linear relationships

### 2. Decision Tree Regressor
- Captures non-linear patterns
- Simple rule-based model

### 3. Random Forest Regressor
- Ensemble of decision trees
- Reduces overfitting and improves stability

---

## Key Results

- Linear Regression performed well for simple patterns
- Decision Tree overfitted the training data
- Random Forest provided more stable predictions but did not significantly outperform linear regression on this dataset

---

## Evaluation Metrics
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

---

## Tools & Libraries
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Key Learnings
- Data preprocessing is crucial before modeling
- Tree-based models can overfit without tuning
- Ensemble methods improve stability
- Model selection depends on data structure

---

## Author
Built as a machine learning portfolio project for learning and demonstrating regression techniques.
