# 🌸 Iris Flower Classification App

This project is a simple **Machine Learning web app** that predicts the type of **Iris flower** 🌼  
based on sepal and petal measurements using a **Random Forest Classifier**.  
It’s built using **Python**, **Scikit-learn**, and **Streamlit**.

---

## 📊 Project Overview

- The model is trained on the classic **Iris dataset** (150 samples, 3 flower species).
- User inputs sepal & petal dimensions through an interactive Streamlit interface.
- The trained model predicts whether the flower is:
  - *Setosa*  
  - *Versicolor*  
  - *Virginica*

---

## ⚙️ Technologies Used

| Tool / Library | Purpose |
|----------------|----------|
| 🐍 **Python** | Programming language |
| 📦 **Scikit-learn** | ML model (Random Forest Classifier) |
| 📊 **Pandas** | Data handling |
| 🌐 **Streamlit** | Web interface for interaction |

---

## 🧠 How It Works

1. The app loads the Iris dataset from Scikit-learn.  
2. A **Random Forest** model is trained on the features (petal/sepal size).  
3. The user enters input values using **Streamlit sliders**.  
4. The model predicts and displays the flower species instantly.

---

## 🚀 How to Run the App Locally

### 1️⃣ Clone the repository
```bash
git clone https://github.com/<your-username>/iris-flower-classifier.git
cd iris-flower-classifier
