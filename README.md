# Spam–Ham Classification Model

## Overview

This project is a Spam–Ham Classifier built using Natural Language Processing (NLP) techniques to automatically detect whether a message is spam or not.

It uses:

  - NLTK for preprocessing
  
  - CountVectorizer (Bag of Words)
  
  - TF-IDF Vectorization

The model achieves excellent performance with up to 99% accuracy.

## Problem Statement

  Spam messages are a major issue in communication systems. 
  
  This project aims to build an intelligent system that can automatically filter spam messages and improve user experience.
  
## Tech Stack
    Python 🐍
    NLTK
    Scikit-learn
    Pandas, NumPy
    Matplotlib / Seaborn

## Workflow
/screenshot/workflow.png


## NLP Pipeline
   - Text Cleaning (lowercase, punctuation removal)
   
   - Tokenization using NLTK
   
   - Stopword Removal
   
   - Stemming / Lemmatization

## Feature Extraction Techniques

1️⃣ Bag of Words (CountVectorizer)

  - Converts text into frequency-based vectors

  - Captures word occurrence

2️⃣ TF-IDF

  - Weighs words based on importance

  - Reduces impact of common words


## Model Performance
 Technique	  Accuracy
 
 - Bag of Words (BOW)	⭐ 0.99

 - TF-IDF	⭐ 0.98

## Installation & Usage
    # Clone the repository
    git clone https://github.com/your-username/spam-ham-classifier.git
    
    # Move into project folder
    cd spam-ham-classifier
    
    # Install dependencies
    pip install -r requirements.txt
    
    # Run the application
    python app.py

## 🚀 Future Improvements

- Deploy using Streamlit / Flask

- Add Deep Learning models (LSTM, BERT)

- Improve dataset size and diversity

- Real-time spam detection system

## Why This Project?

This project demonstrates:

- Strong NLP fundamentals

- Practical Machine Learning pipeline

- Ability to build real-world applications

## Contributing

Feel free to fork this repository and contribute!

-----

## Author 

Ankit Kumar Sah

Data Science Enthusiast

