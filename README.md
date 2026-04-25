# youtube-churn-prediction
End-to-end ML project with Fast API &amp; Stream lit

# 🎬 YouTube Churn Prediction System

An end-to-end machine learning project that predicts whether a user is likely to churn based on engagement behavior.

---

## 🚀 Features

- Data preprocessing pipeline
- Feature engineering (one-hot encoding, scaling)
- Model training (Logistic Regression, Random Forest, Gradient Boosting)
- Model evaluation (F1-score, ROC-AUC)
- SHAP explainability
- FastAPI backend for real-time predictions
- Streamlit UI for interactive predictions

---

## 🧠 Tech Stack

- Python
- Scikit-learn
- FastAPI
- Streamlit
- SHAP

---

## 📊 How it works

1. User inputs behavior data
2. Data is preprocessed (scaling + encoding)
3. Model predicts churn probability
4. Results displayed via API or UI

---

## 🌐 Run Locally

### 1. Start API
```bash
uvicorn app:app --reload
