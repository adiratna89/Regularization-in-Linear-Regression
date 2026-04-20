
# Regularization in Linear Regression

This project demonstrates how **L1 (Lasso)** and **L2 (Ridge)** regularization can be applied in a Linear Regression workflow using Python and scikit-learn.

The project uses a simple student performance dataset with study hours as the input feature and exam scores as the target variable. It is designed as a beginner-friendly machine learning mini project to understand how regularization helps control model complexity and improve generalization.

## Project Objective

The main objective of this project is to:

- Build a baseline Linear Regression model.
- Apply **L1 Regularization (Lasso)**.
- Apply **L2 Regularization (Ridge)**.
- Compare their performance on a simple regression problem.
- Understand the role of regularization in machine learning.

## Dataset Information

- **Dataset Name:** Rounded hours of Student Scores Dataset
- **Features:** `Hours`
- **Target:** `Scores`

This dataset contains student study hours and corresponding scores.

## Tools & Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Workflow

1. Import required libraries.
2. Load and inspect the dataset.
3. Split the data into training and testing sets.
4. Train a baseline Linear Regression model.
5. Train a **Lasso Regression** model using L1 regularization.
6. Train a **Ridge Regression** model using L2 regularization.
7. Evaluate model performance using training and testing scores.
8. Interpret the effect of regularization.

## Models Implemented

### 1. Linear Regression
A basic regression model used as the baseline.

### 2. Lasso Regression (L1)
Lasso adds a penalty based on the absolute value of coefficients. It helps reduce model complexity and can shrink some coefficients strongly.

### 3. Ridge Regression (L2)
Ridge adds a penalty based on the squared value of coefficients. It reduces the magnitude of coefficients and helps improve model stability.

## Key Learning

This project helps in understanding:

- The concept of regularization in regression.
- The practical use of **L1** and **L2** penalties.
- How regularized models can be implemented using scikit-learn.
- The importance of controlling model complexity in machine learning.

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/adiratna89/regularization-in-linear-regression.git
cd regularization-in-linear-regression
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Run:

- `regularization_linear_regression.ipynb`

## Repository Structure

```bash
Regularization-in-Linear-Regression/
│
├── Regularization in Linear Regression.ipynb
├── rounded_hours_student_scores.csv
├── README.md
└── requirements.txt
```

## Conclusion

This mini project is a simple implementation of regularization techniques in linear regression. It is intended for learning and portfolio demonstration purposes, especially for understanding the basics of Lasso and Ridge regression.

## Author

**Adiratna Kamble**  
Aspiring Data Analyst / Data Scientist / Machine Learning Engineer  
Mumbai, Maharashtra
