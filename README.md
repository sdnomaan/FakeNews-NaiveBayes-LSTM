# 📰 Fake News Classification using Naive Bayes & LSTM

> A Machine Learning & Deep Learning project to detect whether a news article is **Fake** or **Real**.

---

## 📌 Overview
Separating reliable information from misinformation is a major challenge in today’s digital era.  
This project leverages **Natural Language Processing (NLP)** and **Machine Learning** techniques to classify news articles as *genuine* or *fake*.

Two different models are implemented:
- **Naive Bayes** – a simple yet effective probabilistic classifier.
- **LSTM (Long Short-Term Memory)** – a recurrent neural network capable of learning long-term text dependencies.

---

## ✨ Features
- Clean and preprocess raw text (tokenization, stopwords removal, padding).  
- Train and compare two approaches: Naive Bayes and LSTM.  
- Visualize training progress (accuracy and loss).  
- Evaluate models using Accuracy, Precision, Recall, and F1-score.

---

## 📊 Dataset
📌 Download `train.csv` from Kaggle: [Fake News Dataset](https://www.kaggle.com/c/fake-news)
   We use the [Kaggle Fake News Dataset](https://www.kaggle.com/c/fake-news).

| Column  | Description                 |
|---------|-----------------------------|
| `id`    | Unique identifier for a news article |
| `title` | Title of the article         |
| `author`| Author of the article        |
| `text`  | Main body of the article     |
| `label` | 0 = Real, 1 = Fake           |

> 📌 Download `train.csv` from Kaggle and place it in a `data/` directory at the root of the project.

---

## 🚀 How to Run
1. Clone the repo
3. Install dependencies:
   ```bash
   pip install -r requirements.txt

   ```
4. Run the notebook cell by cell to preprocess data, train models, and view results.
