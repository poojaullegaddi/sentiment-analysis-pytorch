# 🎬 Sentiment Analysis using PyTorch & IMDB Dataset

## 📌 Project Overview

This project is a **Sentiment Analysis model** that classifies movie reviews as **Positive** or **Negative** using Natural Language Processing (NLP) and Deep Learning.

Built using:

* PyTorch
* TF-IDF Vectorization
* IMDB Dataset

---

## 🚀 Features

* Text preprocessing using TF-IDF
* Neural Network built with PyTorch
* Trained on real-world IMDB dataset
* Predicts sentiment for custom input text
* Achieves ~75–85% accuracy

---

## 🧠 Tech Stack

* Python
* PyTorch
* Scikit-learn
* Pandas
* Datasets (HuggingFace)

---

## 📂 Project Structure

```
sentiment-analysis-pytorch/
│── app.py
│── sentiment_analysis.ipynb
│── requirements.txt
│── README.md
│── .gitignore
│── assets/
---

## 🧪 Example

Input:

```
I love this movie
```

Output:

```
Positive
```

---

## 📊 Model Details

* TF-IDF Vectorizer (max_features=5000)
* Feedforward Neural Network
* Binary Classification (Sigmoid Activation)
* Loss Function: Binary Cross Entropy
* Optimizer: Adam

---

## ⚠️ Limitations

* Struggles with very short sentences
* Does not understand context deeply (Bag-of-Words limitation)

