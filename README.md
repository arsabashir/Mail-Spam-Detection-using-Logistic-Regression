# 📧 Mail Spam Detection

A machine learning project that classifies emails/messages as **Spam** or **Ham (Not Spam)** using Logistic Regression.

---

## 📌 Overview

This project builds a binary text classifier that detects whether a given message is spam or legitimate. It covers the full ML pipeline — from raw text preprocessing to model prediction.

**How it works:**
1. Raw email/message text is cleaned and preprocessed
2. Labels are encoded (spam = 1, ham = 0)
3. Text is converted to numerical features using feature extraction
4. Logistic Regression model is trained on the data
5. Model predicts whether a new message is spam or ham

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| Pandas & NumPy | Data handling |
| Scikit-learn | Label encoding, feature extraction, Logistic Regression |
| Jupyter Notebook | Development environment |

---

## 📁 Project Structure

```
mail-spam-detection/
│
├── dataset/
│   └── spam.csv                 # Email/SMS dataset
│
├── spam_detection.ipynb         # Main notebook
├── requirements.txt             # Python dependencies
└── README.md
```

---

## ⚙️ Setup & Usage

### 1. Clone the repository
```bash
git clone https://github.com/your-username/mail-spam-detection.git
cd mail-spam-detection
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Open the notebook
```
Open spam_detection.ipynb in Jupyter Notebook or Google Colab
```

---

## 🔄 ML Pipeline

1. **Data Preprocessing** — Removing nulls, cleaning text (lowercasing, punctuation removal)
2. **Label Encoding** — Converting spam/ham labels to 1/0
3. **Feature Extraction** — TF-IDF Vectorizer to convert text into numerical vectors
4. **Model Training** — Logistic Regression classifier
5. **Prediction** — Classifying unseen messages as spam or ham

---

## 📊 Dataset

- **Source:** [SMS Spam Collection Dataset – Kaggle](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)
- **Classes:** Spam / Ham
- **Size:** ~5,500 messages

---

## 🔮 Future Improvements

- [ ] Try Naive Bayes and SVM for comparison
- [ ] Build a simple web interface using Flask
- [ ] Add model accuracy and confusion matrix visualizations
- [ ] Deploy as an API

---

## 🙋‍♀️ Author

**Arsa**  
AI Program Student | Aspiring Full-Stack Developer  
[GitHub](https://github.com/your-username) • [LinkedIn](https://linkedin.com/in/your-profile)

---

## 📄 License

This project is open source under the [MIT License](LICENSE).
