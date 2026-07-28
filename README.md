# 📧 Email Spam Detection using Machine Learning

A Machine Learning project that classifies emails as **Spam** or **Ham (Not Spam)** using Natural Language Processing (NLP) and machine learning algorithms. The project preprocesses email text, converts it into numerical features using TF-IDF Vectorization, trains multiple classification models, and predicts whether a new email is spam or legitimate.

---

# 🚀 Project Overview

Email spam is one of the most common cybersecurity problems. Spam emails often contain advertisements, phishing attempts, scams, or malicious links.

This project uses Natural Language Processing (NLP) techniques and Machine Learning algorithms to automatically classify emails into:

- 📩 Ham (Legitimate Email)
- 🚫 Spam Email

The trained model can predict whether any new email is spam or not.

---

# 🎯 Business Objective

The objective of this project is to:

- Detect spam emails automatically.
- Reduce unwanted emails reaching users.
- Improve email security.
- Compare multiple machine learning models.
- Deploy the best model for real-time predictions.

---

# 📂 Dataset

The dataset contains two columns:

| Column | Description |
|----------|-------------|
| text | Email Message |
| spam | Target Variable (0 = Ham, 1 = Spam) |

Example:

| Email | Label |
|--------|-------|
| Hey, are we meeting tomorrow? | Ham |
| Claim your FREE iPhone now!! | Spam |

---

# 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- NLTK
- Joblib

---

# 🔍 Natural Language Processing (NLP)

The following preprocessing steps were applied:

- Convert text to lowercase
- Remove punctuation
- Remove stopwords
- Tokenization
- Stemming/Lemmatization
- TF-IDF Vectorization

---

# ⚙ Feature Engineering

The cleaned email text was converted into numerical vectors using:

- **TF-IDF Vectorizer**

This converts text into machine-understandable numerical features.

---

# 🤖 Machine Learning Models

The following models were trained and evaluated:

- Logistic Regression
- Multinomial Naive Bayes
- Support Vector Machine (SVM)
- Decision Tree
- Random Forest
- Gradient Boosting
- K-Nearest Neighbors

---

# 📊 Model Evaluation

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Classification Report
- Cross Validation

---

# 🏆 Best Model

The model with the highest evaluation metrics was selected as the final model.

The final model was saved using **Joblib**.

```python
joblib.dump(best_model, "spam_detector.pkl")
```

---

# 📧 Example Prediction

Input Emails:

```text
Hey, are we still meeting tomorrow at 10 AM?

URGENT! Claim your $1000 Walmart gift card today.

Congratulations! You won free iPhone. Click here now.

Hi, How are you?
```

Output:

```text
Email:
Hey, are we still meeting tomorrow at 10 AM?

Prediction:
Ham

------------------------------------------------------

Email:
URGENT! Claim your $1000 Walmart gift card today.

Prediction:
Spam

------------------------------------------------------

Email:
Congratulations! You won free iPhone. Click here now.

Prediction:
Spam

------------------------------------------------------

Email:
Hi, How are you?

Prediction:
Ham
```

---


# 📸 Sample Prediction

Example Output:

```
Email:
URGENT! Claim your $1000 Walmart gift card today.

Prediction:
Spam
```

```
Email:
Hey, are we still meeting tomorrow at 10 AM?

Prediction:
Ham
```

---

# 📌 Future Improvements

- Deep Learning (LSTM/BERT)
- Streamlit Web Application
- Email API Integration
- Real-Time Gmail Spam Detection
- Model Explainability using SHAP

---

# 👨‍💻 Author

**Ram Vilas Hasanapuram**

---

## ⭐ If you found this project useful, don't forget to star the repository!