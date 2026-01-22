# movie-recommendation-system-ml
# 🎬 Movie Recommendation System using Machine Learning

## 📌 Overview
This project is a content-based movie recommendation system that suggests similar movies based on user input.  
It uses Natural Language Processing (NLP) techniques to analyze movie metadata and recommend relevant movies.

---

## 🚀 Features
- Content-based recommendation
- Uses movie overview, genres, keywords, and tagline
- TF-IDF vectorization
- Cosine similarity for recommendation
- Beginner-friendly and easy to understand

---

## 🛠️ Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- NLP (TF-IDF)
- Google Colab

---

## 📂 Dataset
TMDB 5000 Movies Dataset

---

## ⚙️ How It Works
1. Load and clean the dataset
2. Extract text from genres and keywords
3. Combine multiple features into a single text column
4. Convert text to numerical vectors using TF-IDF
5. Compute cosine similarity
6. Recommend top 5 similar movies

---

## ▶️ Usage
```python
recommend_movies("Avatar")
