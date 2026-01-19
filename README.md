# 🎬 Sentiment Analysis on IMDB Movie Reviews

A professional Machine Learning project that classifies movie reviews into positive or negative sentiments using Natural Language Processing (NLP) and Logistic Regression.

## 📁 Project Structure

```text
sentiment-analysis/
├── data/                 # Raw dataset (IMDB Dataset.csv)
├── notebooks/           # Jupyter notebooks for analysis and experimentation
│   └── analysis.ipynb   # Main analysis and model training notebook
├── models/              # Serialized model and vectorizer artifacts (.pkl)
├── assets/              # Generated visualizations and performance plots
├── .gitignore           # Git ignore rules for large files and environment
└── requirements.txt     # Python dependencies
```

## 🎯 Key Features
- **Data Preprocessing**: Includes HTML tag removal, tokenization, stemming (SnowballStemmer), and stopword elimination.
- **TF-IDF Vectorization**: Converts textual data into a numerical format suitable for machine learning.
- **Logistic Regression**: A robust classification model achieving ~88-90% accuracy.
- **Interactive Predictor**: An IPython widget interface to test the model with your own reviews in real-time.

## 🚀 Setup Instructions

### 1. Prerequisites
Ensure you have Python 3.8+ installed.

### 2. Installation
```bash
# Navigate to the project directory
cd sentiment-analysis

# Install required packages
pip install -r requirements.txt
```

### 3. Usage
1. Open `notebooks/analysis.ipynb` in your preferred editor (VS Code, Jupyter Lab, etc.).
2. Run all cells to train the model and see the evaluation results.
3. Use the interactive text box at the bottom of the notebook to predict sentiment for custom text.

## 📊 Results Summary
The model generates a confusion matrix and a classification report. Key visualizations are automatically saved to the `assets/` directory.

## ⚠️ Important Note
The `IMDB Dataset.csv` is excluded from Git due to its size. Please ensure it is placed in the `data/` folder before running the notebook.

## 📄 License
MIT License - Feel free to use for educational purposes.
