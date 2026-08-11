# 🧪 Molecular Solubility Prediction using Machine Learning

A Machine Learning regression project that predicts the **aqueous solubility of molecules** using molecular descriptors. The project implements and compares **Linear Regression** and **Random Forest Regression** models using Python and Scikit-learn.

The project follows a complete beginner-friendly Machine Learning workflow — from loading and exploring the dataset to training models, evaluating their performance, and visualizing predictions.

---

## 📌 Project Overview

Predicting the solubility of chemical compounds is an important problem in areas such as **drug discovery, pharmaceutical research, and computational chemistry**.

In this project, molecular descriptors are used as input features to train Machine Learning models that predict the solubility of a molecule.

Two regression algorithms are implemented:

- 📈 Linear Regression
- 🌲 Random Forest Regression

The models are evaluated and compared using:

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## 🎯 Objectives

The main objectives of this project are:

- Understand the fundamentals of Machine Learning regression.
- Work with a real-world molecular dataset.
- Perform data preprocessing and feature-target separation.
- Split the dataset into training and testing sets.
- Train Linear Regression and Random Forest models.
- Evaluate model performance using regression metrics.
- Compare the performance of different models.
- Visualize actual vs. predicted values.

---

## 📊 Dataset

The project uses the **Delaney Solubility Dataset**, which contains molecular descriptors and experimentally measured aqueous solubility values.

### Target Variable

The target variable represents the **measured solubility of the molecule**.

### Features

The dataset contains numerical molecular descriptors that describe different properties of the molecules.

The general structure is:

```text
Molecular Descriptors → Machine Learning Model → Predicted Solubility
```

---

## 🔄 Machine Learning Workflow

```text
             Dataset
                │
                ▼
       Data Exploration
                │
                ▼
       Feature / Target Split
                │
                ▼
        Train-Test Split
             (80/20)
                │
        ┌───────┴────────┐
        ▼                ▼
 Linear Regression   Random Forest
        │                │
        └───────┬────────┘
                ▼
       Model Predictions
                │
                ▼
       Model Evaluation
                │
                ▼
      Visualization & Comparison
```

---

## 🤖 Models Used

### 1. Linear Regression

Linear Regression is used as the baseline model.

It attempts to model the relationship between the input molecular descriptors and molecular solubility using a linear relationship.

```python
from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(X_train, y_train)

y_pred = model.predict(X_test)
```

### 2. Random Forest Regressor

Random Forest is an ensemble Machine Learning algorithm that combines multiple decision trees to make predictions.

It can capture more complex and non-linear relationships between molecular descriptors and solubility.

```python
from sklearn.ensemble import RandomForestRegressor

model = RandomForestRegressor()
model.fit(X_train, y_train)

y_pred = model.predict(X_test)
```

---

## 📏 Evaluation Metrics

### Mean Squared Error (MSE)

MSE measures the average squared difference between the actual and predicted values.

Lower MSE indicates better performance.

\[
MSE = \frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y_i})^2
\]

---

### Root Mean Squared Error (RMSE)

RMSE is the square root of MSE.

It represents the prediction error in the same units as the target variable.

\[
RMSE = \sqrt{MSE}
\]

Lower RMSE generally indicates better predictions.

---

### R² Score

R² measures how well the model explains the variation in the target variable.

A value closer to **1** indicates better performance.

```python
from sklearn.metrics import mean_squared_error, r2_score

mse = mean_squared_error(y_test, y_pred)
rmse = mse ** 0.5
r2 = r2_score(y_test, y_pred)
```

---

## 📈 Visualization

The project includes visualizations to compare:

**Actual Solubility vs. Predicted Solubility**

A scatter plot is used to understand how closely the model's predictions follow the actual values.

A model performing well should have predictions relatively close to the ideal prediction line.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| 🐍 Python | Programming language |
| 🐼 Pandas | Data manipulation |
| 🔢 NumPy | Numerical operations |
| 🤖 Scikit-learn | Machine Learning |
| 📊 Matplotlib | Data visualization |
| 📓 Jupyter Notebook / Google Colab | Development environment |

---

## 📂 Project Structure

```text
Molecular-Solubility-Prediction/
│
├── 📓 Molecular_Solubility_Prediction.ipynb
├── 📄 delaney_solubility_with_descriptors.csv
├── 📄 README.md
```

> File names can be changed according to the actual files in your repository.

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
[git clone https://github.com/YOUR_USERNAME/Molecular-Solubility-Prediction.git](https://github.com/Rohit30526/ML-regression-project.git)
```

### 2. Install Dependencies

```bash
pip install -r matplotlib
pip install pandas
pip install NumPy
pip install scikit-learn
```

### 3. Run the Notebook

Open the notebook using:

```bash
jupyter notebook
```

or upload the `.ipynb` file to **Google Colab**.

---

## 📦 Requirements

Create a `requirements.txt` file containing:

```text
pandas
numpy
scikit-learn
matplotlib
jupyter
```

---

## 🔬 Results

The project compares the performance of Linear Regression and Random Forest Regression based on their evaluation metrics.

| Model | Train MSE | Train R2 | Test MSE | Test R2 |
|---|---:|---:|---:| ---:|
| Linear Regression | 1.007536 | 0.764505 | 1.020695 | 0.789162 |
| Random Forest Regressor | 1.028228 | 0.759669 | 1.407688 | 0.709223 |


The model with the lower RMSE/MSE and higher R² score provides better predictive performance on the test dataset.

---

## 💡 Key Learnings

Through this project, I learned how to:

- Work with a real-world Machine Learning dataset.
- Understand features and target variables.
- Perform train-test splitting.
- Build regression models using Scikit-learn.
- Compare different Machine Learning algorithms.
- Calculate MSE, RMSE, and R² Score.
- Visualize model predictions.
- Understand the difference between baseline and ensemble models.

---

## 🔮 Future Improvements

Possible improvements for this project include:

- Hyperparameter tuning of the Random Forest model.
- Testing additional regression algorithms.
- Feature selection and engineering.
- Cross-validation.
- Comparing more evaluation metrics.
- Building an interactive prediction interface using **Streamlit**.
- Deploying the trained model as a web application.

---

## 📚 Reference

This project was inspired by the following Machine Learning tutorial:

**Build your first machine learning model in Python — Data Professor**

[YouTube Tutorial](https://www.youtube.com/watch?v=29ZQ3TDGgRQ&utm_source=chatgpt.com)

The tutorial demonstrates building a first Machine Learning regression model in Python using Scikit-learn, including train-test splitting, Linear Regression, Random Forest Regression, model evaluation, and visualization. citeturn0search3

---

## 👨‍💻 Author

**Rohit Yadav**

B.Tech — Artificial Intelligence & Machine Learning

---

## ⭐ If you found this project useful

Consider giving the repository a ⭐ on GitHub!
