# Spotify Lyric Search 🎵

A deep learning–based text identification system that predicts the **Song Title**
and **Artist** from a small snippet of lyrics using **semantic similarity**.

This project uses **Sentence-BERT (PyTorch)** to generate lyric embeddings and
retrieves the most relevant song using **cosine similarity**.

---

## 📌 Project Overview

Given a short lyric snippet as input, the system:
1. Preprocesses the text
2. Converts lyrics into dense vector embeddings
3. Matches the query against a database of 50k+ Spotify songs
4. Returns the most likely song title and artist

---

## 🧠 Model Used

- **Sentence-BERT**: `all-MiniLM-L6-v2`
- Framework: **PyTorch**
- Similarity Metric: **Cosine Similarity**

This approach avoids large multi-class classification and scales efficiently
to tens of thousands of songs.

---

## 📊 Dataset

**Spotify 50k+ Songs Dataset**

Required columns:
- `song_name`
- `artist`
- `lyrics`

---

## ⚙️ Tech Stack

- Python
- PyTorch
- Sentence-Transformers
- Pandas
- NumPy
- Scikit-learn

---

## 🧪 Model Evaluation

Accuracy is evaluated using **Top-1 Retrieval Accuracy**:

A prediction is considered correct if the retrieved song title matches the
original song from which the lyric snippet was taken.

**Achieved Accuracy:** ~90–95% on random lyric snippets.

---

## ▶️ How to Run

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Open and run the notebook:
   ```
   spotify_lyric_search.ipynb
   ```

3. Example query:
   ```python
   predict_song("we were both young when I first saw you")
   ```

---

## 📂 Project Structure

```
spotify-lyric-search/
│
├── data/
│   └── spotify_lyrics.csv
├── spotify_lyric_search.ipynb
├── requirements.txt
└── README.md
```

---

## ✅ Output

- Predicted song title
- Artist name
- Similarity confidence score

---

## 🚀 Future Improvements

- FAISS for faster retrieval
- Fine-tuning Sentence-BERT
- Web app using Streamlit or Flask
