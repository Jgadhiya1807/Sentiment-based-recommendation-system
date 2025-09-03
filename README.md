# 🛒 Sentiment-Based Product Recommendation System

## 📌 Overview
This project combines **Sentiment Analysis** and **Recommendation Systems** to enhance product suggestions based on customer reviews. It leverages machine learning models to predict user sentiment from text reviews and integrates collaborative filtering to recommend relevant products.

---

## 🚀 Features
- **Exploratory Data Analysis (EDA):**  
  - Detects inconsistencies between review ratings and sentiment labels.  
- **Text Preprocessing:**  
  - Cleaning, tokenization, stopword removal, TF-IDF vectorization.  
- **Sentiment Classification Models:**  
  - Logistic Regression  
  - Naive Bayes  
  - XGBoost Classifier  
- **Imbalance Handling:**  
  - SMOTE oversampling for balanced training.  
- **Recommendation System:**  
  - User-User Collaborative Filtering  
  - Item-Item Collaborative Filtering  
- **Evaluation Metrics:**  
  - Accuracy, Precision, Recall, F1-score, RMSE for recommendations.  

---

## 🛠️ Tech Stack
- **Language:** Python  
- **Libraries:** NumPy, Pandas, Scikit-learn, NLTK, XGBoost, Matplotlib, Seaborn  
- **Notebook:** Jupyter Notebook (`.ipynb`)  

---
## Results
- Sentiment classifiers achieved high precision/recall for positive reviews.
- SMOTE improved detection of minority (negative) class.
- User based model gave a lower RMSE when compared to item based model.

## Note
- Processed data files and generated model are under the pkl package. Can be used directly to integrate or create a new model.
