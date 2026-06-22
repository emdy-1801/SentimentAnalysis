# Sentiment Analysis using Machine Learning

A Python-based Natural Language Processing (NLP) project designed to analyze and classify textual sentiment from a dedicated text corpus using machine learning classifiers.

## 📌 Project Overview
This repository contains a Jupyter Notebook demonstrating a clean, streamlined NLP classification pipeline. The project focuses on transforming an unstructured text corpus into numerical vectors and training machine learning models to accurately predict sentiment classes.

## 📊 Workflow & Pipeline
1.  **Corpus Loading:** Import and inspect the text dataset (corpus) to analyze the distribution of text samples and sentiment categories.
2.  **Feature Extraction (Vectorization):** Convert the raw text documents from the corpus into a numerical feature matrix using Scikit-Learn's vectorizers (e.g., TF-IDF or Bag-of-Words).
3.  **Train-Test Split:** Partition the vectorised features and target labels into training and evaluation sets.
4.  **Model Training:** Train machine learning classifiers on the processed data to learn sentiment patterns.
5.  **Evaluation:** Validate the model's performance on unseen test data using standard classification metrics.

## 🛠️ Technologies & Libraries Used
* **Python 3.13**
* **Pandas & NumPy** - For data handling, corpus manipulation, and matrix operations
* **Scikit-Learn** - For text vectorization, data splitting, model training, and performance evaluation

---
