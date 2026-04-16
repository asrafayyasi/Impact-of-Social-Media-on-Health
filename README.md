# 📊 Social Media Usage & Mental Health Analysis

## 📌 Overview

This project analyzes the impact of social media usage on students’ mental health, sleep patterns, and academic performance. The goal is to uncover key behavioral patterns and build a predictive model to estimate mental health scores.

---

## 🎯 Objectives

* Analyze the relationship between social media usage and mental health
* Identify the impact on sleep and academic performance
* Determine optimal usage patterns
* Build a regression model to predict mental health scores

---

## 📂 Dataset

* Source: Kaggle – *Impact of Social Media on Health Dataset*
* Total records: **1,706 students**
* Contains both numerical and categorical variables

### Key Features:

* `Avg_Daily_Usage_Hours`
* `Sleep_Hours_Per_Night`
* `Mental_Health_Score`
* `Affects_Academic_Performance`

---

## 🔍 Exploratory Data Analysis (EDA)

### 📱 Social Media Usage Distribution

* Most students spend **4–6 hours per day**, with a peak around **5 hours**

### 🧠 Mental Health Impact

* Strong negative correlation (**-0.82**) between usage and mental health
* Higher usage → lower mental health scores

### 😴 Sleep Relationship

* Increased usage is associated with reduced sleep duration

### 📚 Academic Performance

* Usage above **5–7 hours/day** is linked to declining academic performance

---

## 🤖 Modeling

### 🎯 Goal

Predict **Mental Health Score** based on behavioral features

### Features Used

* Avg_Daily_Usage_Hours
* Sleep_Hours_Per_Night

### Models Tested

* Linear Regression
* K-Nearest Neighbors (KNN)
* Random Forest
* Support Vector Machine (SVM)
* Gradient Boosting

---

## 📊 Model Performance

| Model             | MSE        | R²         |
| ----------------- | ---------- | ---------- |
| Gradient Boosting | **0.3998** | **0.7601** |
| SVM               | 0.4022     | 0.7586     |
| KNN               | 0.4281     | 0.7431     |
| Linear Regression | 0.4755     | 0.7147     |
| Random Forest     | 0.5146     | 0.6912     |

🏆 **Best Model: Gradient Boosting**

---

## 🔑 Key Findings

* Social media usage above **6 hours/day** significantly lowers mental health scores
* Strong negative correlation (**-0.82**) confirms the relationship
* Higher usage reduces sleep duration
* Excessive usage is linked to declining academic performance

---

## 💡 Recommendations

* Maintain social media usage within **2–4 hours/day**
* Prioritize adequate sleep
* Increase awareness of excessive usage risks
* Promote digital well-being programs in educational environments

---

## 🧠 Conclusion

Excessive social media usage negatively impacts mental health, sleep, and academic performance. Moderate usage combined with healthy habits can improve overall well-being.

---

## 🛠️ Tools & Technologies

* Python
* Pandas
* Seaborn & Matplotlib
* Scikit-learn

---

## 🔗 Project Links

* 📊 Presentation (Canva): *[https://canva.link/yjqx77lbz8n7hha]*


---

## 👤 Author

**Asraf Ayyasi Putra**
Aspiring Data Analyst / Data Scientist

---

⭐ If you find this project useful, feel free to give it a star!
