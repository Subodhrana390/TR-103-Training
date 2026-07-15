# Sentiment Analysis Project Portfolio

This directory contains a unified sentiment analysis implementation in a single notebook, showcasing both lexicon-based sentiment analysis and machine learning-based classification.

---

## 📊 Implementation Overviews

The project is structured into two main parts in [analysis.ipynb](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/SentimentAnalysis/analysis.ipynb):

### Part 1: Classic Literature Sentiment Analysis (Jane Austen Novels)
*   **Objective**: Analyze narrative sentiment trajectories and word contributions across Jane Austen's major novels.
*   **Method**: Lexicon-based approach using the **Bing Sentiment Lexicon** (positive/negative opinion words).
*   **Key Steps**:
    1.  **Automated Asset Downloads**: Fetches raw novels from Project Gutenberg and opinion lexicons automatically.
    2.  **Tidy Text Parsing**: Tokenizes novels into lowercase words, tracking line and chapter numbers.
    3.  **Sentiment Mapping**: Connects words to the lexicon to identify positive/negative sentiments.
    4.  **Trajectory Analysis**: Splits *Emma* into 80-line chunks, calculates rolling net sentiment, and plots the trajectory.
    5.  **Word Contributions**: Identifies words contributing most to sentiment and visualizes them.
    6.  **Comparison Word Cloud**: Generates a word cloud colored by sentiment classification (Green for positive, Red for negative).

### Part 2: Movie Review Sentiment Classification (IMDb Dataset)
*   **Objective**: Train a machine learning classifier to predict binary sentiment polarity (positive/negative) of movie reviews.
*   **Dataset**: **Large Movie Review Dataset (aclImdb)** containing 50,000 highly polarized movie reviews (balanced 25k train / 25k test).
*   **Method**: Machine Learning approach utilizing TF-IDF (Term Frequency-Inverse Document Frequency) text vectorization and a **Logistic Regression** classifier.
*   **Key Steps**:
    1.  **Data Loading**: Loads 50,000 review text files dynamically from directory splits (`pos`/`neg`).
    2.  **Exploratory Data Analysis (EDA)**: Analyzes class balances and visualizes review length (word counts) distributions.
    3.  **Data Preprocessing**: Cleans HTML tags (e.g. `<br />`) and non-alphabetic characters.
    4.  **Feature Extraction**: Vectorizes text using `TfidfVectorizer` (with English stop words and unigram/bigram ranges).
    5.  **Model Training**: Trains a `LogisticRegression` model on the 25k train reviews.
    6.  **Performance Evaluation**: Computes test accuracy, classification metrics (Precision, Recall, F1), and plots a **Confusion Matrix** heatmap along with the **ROC-AUC Curve**.
    7.  **Feature Importance**: Identifies and plots the top 15 words influencing positive and negative classification.
    8.  **Interactive Inference**: Implements a `predict_sentiment` function for testing arbitrary review sentences.

---

## 📂 Project Directory Structure

*   [analysis.ipynb](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/SentimentAnalysis/analysis.ipynb): Unified notebook containing both Part 1 (Classic Literature) and Part 2 (IMDb Movie Review Classification) pipelines.
*   [requirements.txt](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/SentimentAnalysis/requirements.txt): File containing Python packages required for this project portfolio.
*   `books/`: Directory containing downloaded text files of Austen's novels.
*   `lexicon/`: Directory containing the downloaded Bing Lexicon files.
*   `aclImdb/`: Directory containing the movie reviews dataset split into `train` and `test` sub-folders.

---

## 🛠️ Setup & Installation

### 1. Prerequisites
Ensure you have **Python 3.8+** installed.

### 2. Install Dependencies
Run the command below in your terminal:
```bash
pip install -r requirements.txt
```

---

## 🚀 How to Run

1. Open [analysis.ipynb](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/SentimentAnalysis/analysis.ipynb) in your editor (VS Code, Jupyter Notebook, JupyterLab, etc.).
2. Execute all cells sequentially.
3. The notebook will run both the lexicon-based analysis on novels and the machine learning model training on IMDb movie reviews.


