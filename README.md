# Random Forest Classification: Diabetes Prediction

## 📌 Project Overview

This project builds a machine learning model to predict the likelihood of diabetes using patient health data. A Random Forest classifier is used to capture nonlinear relationships and improve prediction accuracy.

---

## 🎯 Objective

To identify key health factors associated with diabetes and develop a classification model that can predict outcomes based on patient features.

---

## 📊 Dataset Features

* Glucose
* Blood Pressure
* BMI
* Age
* Insulin
* Skin Thickness
* Diabetes Pedigree Function
* Outcome (target variable)

---

## 🧠 Workflow

### 1. Data Exploration

* Loaded and inspected dataset
* Reviewed feature distributions and class balance

### 2. Data Preprocessing

* Handled missing or zero values
* Scaled / prepared features for modeling

### 3. Modeling

* Applied Random Forest Classifier
* Tuned model using GridSearchCV

### 4. Evaluation

* Accuracy
* Precision
* Recall
* F1 Score

---

## ⚙️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib / Seaborn

---

## 📈 Key Insights

* Glucose levels are the strongest predictor of diabetes
* BMI and age contribute significantly to risk
* Ensemble models improve classification performance over single models

---

## 💡 Business Relevance

This type of model can support:

* Early diabetes risk detection
* Healthcare decision support systems
* Preventative care strategies

---

## 🚀 How to Run

### Install dependencies

```bash
pip install -r requirements.txt
```

### Run the notebook

Open:

```
src/explore.ipynb
```

---

## 🔮 Future Improvements

* Add ROC-AUC and confusion matrix visualization
* Compare with other models (Logistic Regression, XGBoost)
* Deploy as a web app for real-time predictions

---

## 👤 Author

Scott Whitfield
Data Analyst | Machine Learning Enthusiast
