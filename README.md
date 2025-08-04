# 📰 Fake News Detector

A machine learning-based web tool that detects whether a given news article is real or fake. This project uses natural language processing (NLP) to train a classification model on a labeled dataset of news articles. The goal is to help users quickly assess the credibility of text-based information, especially in an age of misinformation.

## Features

- Input any news headline or article
- Uses a trained NLP model for classification
- Outputs whether the news is **Real** or **Fake**
- Clean and user-friendly prediction demo
- Based on logistic regression and TF-IDF vectorization


## Model Overview

- **Dataset**: Kaggle Fake News Dataset (`train.csv`, `test.csv`)
- **Preprocessing**:
  - Lowercasing
  - Stopword removal
  - Tokenization using `nltk` and `spaCy`
- **Vectorization**: `TfidfVectorizer`
- **Model**: `LogisticRegression`
- **Output**: `1` for **Fake**, `0` for **Real**

The model is saved using `joblib` as `text_clf.pkl`.

## 💻 How to Run

1. **Clone the repo**  
```bash
git clone https://github.com/yourusername/Fake-News-Detector.git
cd Fake-News-Detector
```

2. **Install dependencies**  
```bash
pip install -r requirements.txt
```


3. **Run the Notebook**  

Open FakeNewsDetector.ipynb and run all cells to train the model (or load the exisiting one)



4. **How to Make Predictions**  
```python
import joblib

model = joblib.load('text_clf.pkl')
sample = "Your news article text here"
prediction = model.predict([sample])

if prediction[0] == 1:
    print("Fake News")
else:
    print("Real News")
```

## Contact

Made by Om Goswami - Feel free to reach out if you have any feedback or want to collaborate!!
