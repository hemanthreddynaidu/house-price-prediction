# 🏠 House Price Prediction using Machine Learning

## 📖 Overview

This project predicts residential house prices using machine learning techniques on the Kaggle **House Prices: Advanced Regression Techniques** dataset.

The objective of this project is to build an accurate regression model by performing data preprocessing, exploratory data analysis, feature engineering, model training, and evaluation.

---

## 🎯 Problem Statement

House prices depend on multiple factors such as location, overall quality, living area, garage size, basement area, and year built. The goal of this project is to develop a machine learning model capable of predicting the selling price of a house based on these features.

---

## 📂 Dataset

**Source:** Kaggle – House Prices: Advanced Regression Techniques

The dataset contains information about residential houses with various numerical and categorical features along with their sale prices.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

---

## 🔄 Project Workflow

### 1. Data Collection
- Imported the Kaggle House Prices dataset.

### 2. Data Preprocessing
- Removed unnecessary columns.
- Handled missing values.
- Converted categorical features into numerical values.
- Prepared the dataset for machine learning.

### 3. Exploratory Data Analysis (EDA)
- Analyzed feature distributions.
- Identified correlations between variables.
- Visualized important relationships using graphs.

### 4. Feature Engineering
- Selected important features.
- Improved data quality for better model performance.

### 5. Model Training
The following regression models were trained and compared:

- Linear Regression
- Random Forest Regressor
- XGBoost Regressor

### 6. Model Evaluation

The models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### 7. Prediction

The trained model predicts house sale prices for unseen data.

---

## 📈 Results

Among all the trained models, **XGBoost Regressor** achieved the best prediction performance with the lowest prediction error and highest accuracy.

---

## 📁 Repository Structure

```
house-price-prediction/
│
├── House_Price_Prediction.ipynb
├── train.csv
├── test.csv
├── requirements.txt
└── README.md
```

---

## ▶️ Installation

Clone the repository

```bash
git clone https://github.com/hemanthreddynaidu/house-price-prediction.git
```

Install required libraries

```bash
pip install -r requirements.txt
```

Run the Jupyter Notebook

```bash
jupyter notebook
```

---

## 🚀 Future Improvements

- Hyperparameter tuning
- Cross-validation
- Feature importance visualization
- Model deployment using Streamlit
- Improve prediction accuracy using ensemble techniques

---

## 📚 Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis
- Feature Engineering
- Regression Analysis
- Model Evaluation
- Machine Learning Pipeline
- Python Programming

---

## 👨‍💻 Author

**Hemanth Reddy Naidu**

B.Tech – Computer Science Engineering (AI & ML)

GitHub: https://github.com/hemanthreddynaidu

---

## ⭐ Acknowledgement

This project was developed as part of my Machine Learning learning journey using the Kaggle **House Prices: Advanced Regression Techniques** dataset.
