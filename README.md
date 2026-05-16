# 🏥 Medical Insurance Cost Prediction using Polynomial Regression

This project predicts medical insurance charges based on personal and health-related features using Machine Learning. It explores how factors like age, BMI, smoking habits, and region affect insurance costs and applies Polynomial Regression to capture non-linear relationships.

---

## 📌 Project Overview

Insurance companies calculate charges based on risk factors. This project builds a regression model to estimate insurance costs using demographic and health data.

The model compares Linear Regression with Polynomial Regression to improve prediction accuracy.

---

## 📊 Dataset

The dataset is taken from Kaggle:

🔗 https://www.kaggle.com/datasets/mirichoi0218/insurance

### Features:
- age
- sex
- bmi
- children
- smoker
- region

### Target:
- charges (medical insurance cost)

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## 🔄 Workflow

1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Categorical Encoding (One-Hot Encoding)
4. Train-Test Split
5. Polynomial Feature Transformation
6. Model Training (Linear Regression)
7. Model Evaluation

---

## 📈 Model Used

- Linear Regression
- Polynomial Regression (Degree = 2)

Polynomial regression helps capture non-linear relationships between features and insurance charges.

---

## 📊 Results

- R² Score: ~0.86
- Improved performance compared to Linear Regression

---

## 📉 Visualizations

- Actual vs Predicted Plot

---

## 🧠 Key Insights

- Smokers have significantly higher insurance costs
- BMI and age show non-linear impact on charges
- Polynomial Regression improves prediction accuracy

---

## 🚀 How to Run

```bash
git clone https://github.com/your-username/medical-insurance-cost-prediction.git
cd medical-insurance-cost-prediction
pip install -r requirements.txt
