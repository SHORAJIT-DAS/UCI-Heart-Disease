#  Heart Disease Analysis & Cholesterol Prediction

##  Overview

This project analyzes the UCI Heart Disease dataset and builds a machine learning model to predict cholesterol levels. The focus is on understanding real-world messy data, making justified preprocessing decisions, and interpreting results.

---

##  Dataset

* Source: UCI Heart Disease Dataset (Cleveland subset)
* Rows: 303
* Features: 14 clinical attributes

---

##  Phase 1: Data Understanding

### Cholesterol Distribution

![Cholesterol Distribution](images/cholestrol.png)

The distribution is right-skewed, indicating the presence of outliers and variability in cholesterol levels.

---

### Age vs Cholesterol

![Age vs Cholesterol]

There is no strong linear relationship between age and cholesterol.

---


---

## ⚙️ Phase 2: Feature Engineering

### Cardio Load Feature

![Cardio Load](images/cardio.png)

A new feature `cardio_load = age × thalach` was created to represent cardiovascular stress.

---

## 🤖 Phase 4: Model

* Model: Linear Regression
* Evaluation Metrics:

  * R² Score: *your value here*
  * MAE: *your value here*

---

## 📈 Key Insights

* Cholesterol is difficult to predict using limited clinical variables
* Weak correlations suggest missing lifestyle/genetic factors
* Feature engineering slightly improves interpretability

---

##  Limitations

* Small dataset size
* Missing real-world variables like diet and genetics
* Linear model assumptions may not hold

---

## 🚀 Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib & Seaborn
* Scikit-learn

---


