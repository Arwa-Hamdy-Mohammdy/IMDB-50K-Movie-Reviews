# 🎬 IMDB Sentiment Analysis using NLP & Machine Learning

## 📌 Project Overview

This project performs **Sentiment Analysis** on IMDB movie reviews using Natural Language Processing (NLP) and Machine Learning techniques.

The goal is to classify each movie review as either:

- 😊 Positive
- 😞 Negative

The project demonstrates the complete NLP pipeline from raw text preprocessing to model training and evaluation.

---

## 📂 Dataset

**Dataset:** IMDB 50K Movie Reviews

The dataset contains:

- 25,000 training reviews
- 25,000 testing reviews

Each review is labeled as:

- `pos`
- `neg`

Dataset columns:

| Column | Description |
|---------|-------------|
| text | Original movie review |
| sentiment | Review sentiment (Positive / Negative) |

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn
- Matplotlib

---

## 🔍 Exploratory Data Analysis (EDA)

Performed the following analyses:

- Dataset overview
- Missing value checking
- Class distribution
- Word count analysis
- Review length statistics

Dataset observations:

- Balanced dataset
- 25,000 reviews
- Average review length ≈ 234 words

---

## 🧹 Text Preprocessing

The following NLP preprocessing techniques were applied:

- Convert text to lowercase
- Remove HTML tags
- Remove punctuation
- Tokenization
- Stopword removal
- Lemmatization
- Reconstruct cleaned text

Example:

Original:

```
I absolutely loved this movie! <br /><br /> It was amazing.
```

Processed:

```
absolutely loved movie amazing
```

---

## 🔤 Feature Extraction

Text data was converted into numerical features using:

**TF-IDF Vectorization**

```python
TfidfVectorizer(max_features=5000)
```

The resulting feature matrix size:

```
(25000, 5000)
```

---

## 🤖 Machine Learning Model

Model used:

- Logistic Regression

Dataset split:

- 80% Training
- 20% Testing

---

## 📊 Model Performance

Evaluation Metrics:

| Metric | Score |
|---------|------:|
| Accuracy | **88.06%** |
| Precision | **87.09%** |
| Recall | **89.29%** |
| F1-Score | **88.18%** |

Classification Report:

```
              precision    recall  f1-score

Negative          0.89       0.87      0.88
Positive          0.87       0.89      0.88
```

The model achieved balanced performance across both classes.

---

## 🚀 Predicting New Reviews

The trained model can classify new movie reviews entered by the user.

Example:

```
Input:
"This movie was absolutely amazing. I loved every minute."

Prediction:
Positive 😊
```

Another example:

```
Input:
"The movie was boring and a complete waste of time."

Prediction:
Negative 😞
```

---

## 📁 Project Structure

```
IMDB-Sentiment-Analysis/
│
├── train.csv
├── test.csv
├── Sentiment_Analysis.ipynb
├── README.md
└── requirements.txt
```

---

## 📈 Future Improvements

Possible enhancements include:

- Word2Vec embeddings
- GloVe embeddings
- FastText
- BERT
- RoBERTa
- Hyperparameter tuning
- POS-aware Lemmatization
- Model comparison (SVM, Random Forest, Naive Bayes)

---

## 🎯 Learning Outcomes

Through this project I learned:

- NLP preprocessing pipeline
- Text cleaning techniques
- Tokenization
- Stopword removal
- Lemmatization
- TF-IDF Vectorization
- Text classification
- Logistic Regression
- Model evaluation using Accuracy, Precision, Recall, and F1-score
- Predicting sentiment for unseen movie reviews

---

## 👩‍💻 Author

**Arwa Abdelrahman**

Artificial Intelligence & Data Science Student

GitHub: *(Add your GitHub profile here)*
