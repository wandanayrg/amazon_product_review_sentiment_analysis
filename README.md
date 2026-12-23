
# Amazon Product Review Sentiment Analysis

## Project Overview
This project uses Natural Language Processing (NLP) and Machine Learning to classify Amazon product reviews into positive and negative sentiments.

A Logistic Regression model is trained using TF-IDF features to predict the sentiment of customer reviews.

## Objectives
- Load and prepare Amazon product review data.
- Classify reviews as positive or negative.
- Clean and preprocess review text.
- Convert text into numerical features using TF-IDF.
- Train a Logistic Regression classification model.
- Evaluate model performance.
- Predict sentiment for new customer reviews.

## Dataset
Dataset: Amazon Product Reviews

Source: Hugging Face Datasets

Dataset ID: haoxiancl/srinandanv_amazon-product-reviews

Sentiment classification:
- 1–2 stars: Negative
- 4–5 stars: Positive
- 3 stars: Excluded (Neutral)

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK / Regular Expressions
- Matplotlib
- Seaborn
- Hugging Face Datasets
- Joblib
- Jupyter Notebook

## Machine Learning Algorithm
Logistic Regression

## Text Feature Extraction
TF-IDF (Term Frequency–Inverse Document Frequency)

## Model Performance

| Metric | Score |
|---|---:|
| Accuracy | 89.32% |
| Positive F1-score | 93.44% |
| Macro F1-score | 82.37% |
| Weighted F1-score | 89.97% |

## Project Files
- Amazon_Product_Review_Sentiment_Analysis.ipynb
- requirements.txt
- README.md
- sentiment_model.pkl
- tfidf_vectorizer.pkl

## Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project folder:

```bash
cd amazon_product_review_sentiment_analysis
```

Install dependencies:

```bash
py -m pip install -r requirements.txt
```

## Running the Project

Open the notebook in VS Code:

```bash
code Amazon_Product_Review_Sentiment_Analysis.ipynb
```

Run the notebook cells in order.

## Example Predictions

| Customer Review | Predicted Sentiment |
|---|---|
| This product is amazing! | Positive |
| Terrible quality. | Negative |
| The product works perfectly. | Positive |

## Author
Wandana Gunasekara

Codomax Digital Solutions – Internship Project
