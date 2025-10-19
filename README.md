# 📖Amazon_product_Sentment_analysis

This project performs sentiment analysis on Amazon musical instrument reviews. Sentiment analysis is a Natural Language Processing (NLP) technique that classifies text into categories such as positive, negative, or neutral. The goal is to analyze customer opinions and provide insights into product perception.


## 📌 Features

- **Data Collection :**  
  Gathered reviews dataset from Amazon Musical Instruments category.

- **Data Preprocessing :**  
  Handled missing values, duplicates, and cleaned raw text.

- **Text Preprocessing :**  
  Tokenization, stopword removal, lemmatization/stemming, and vectorization.

- **Exploratory Data Analysis (EDA) :**  
  Visualized sentiment distribution, word frequencies, and trends.

- **N-Gram Analysis :**  
  Extracted common bigrams/trigrams to capture contextual meaning.

- **Feature Engineering :**  
  Applied TF-IDF, Bag of Words, and word embeddings for better text representation.

- **Model Selection :**  
  Implemented various machine learning algorithms for classification.

- **Model Evaluation :**  
  Compared models using accuracy, precision, recall, and F1-score.


## 🏗️ Project Architecture / Technologies Used :
```

                 ┌──────────────────────────┐
                 │      🐍 Python (Core)    │
                 └────────────┬─────────────┘
                              │
                              ▼
              ┌────────────────────────────────┐
              │ 💻 Visual Studio Code(VS Code) │
              │ Development Environment (IDE)  │
              └────────────────┬───────────────┘
                              │
                              ▼
         ┌────────────────────────────────────────┐
         │          📊 Data Handling Layer        │
         │        (Pandas, NumPy Libraries)       │
         └──────────────────┬─────────────────────┘
                              │
                              ▼
         ┌────────────────────────────────────────┐
         │        🤖  Machine Learning Layer      │
         │          (Scikit-learn Models)         │
         └──────────────────┬─────────────────────┘
                              │
                              ▼
         ┌────────────────────────────────────────┐
         │  🗣️Natural Language Processing Layer   │
         │         (NLTK, SpaCy Libraries)        │
         └──────────────────┬─────────────────────┘
                              │
                              ▼
         ┌────────────────────────────────────────┐
         │         📈 Visualization Layer         │
         │          (Matplotlib Library)          │
         └────────────────────────────────────────┘
```

## 🚀 Steps to Run the Project

Follow these simple steps to set up and run the project locally 👇  

### 🧩 1. Clone the Repository
```bash
git clone https://github.com/Tarunkumar02/Amazon_product_Sentiment_analysis.git
cd Amazon_product_Sentiment_analysis
```

### ⚙️ 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 📘 Run Jupyter Notebook:
```bash
jupyter notebook
Open the notebook file and execute the cells step by step.
```

## 📊 Results

✅ Sentiment Classification:
Classifies reviews into Positive, Negative, and Neutral categories.

✅ Model Evaluation:
Measured performance using Accuracy, Precision, Recall, and F1-score.

✅ Visual Insights:
Generated visualizations for sentiment distribution, word frequency, and review trends.

## 📜 License

- This project is licensed under the MIT License —
- Feel free to use, modify, and enhance for your own work! 💡
