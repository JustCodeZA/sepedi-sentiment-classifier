# Sepedi Sentiment Classifier

Sentiment analysis on Sepedi and code-switched (Sepedi-English) tweets, built while learning NLP fundamentals.

## What it does
- Cleans and tokenises tweets (removes @mentions, lowercases, strips punctuation)
- Converts tweets to numbers using TF-IDF
- Trains and compares two classifiers: Logistic Regression and Naive Bayes
- Checks whether code-switched tweets are easier or harder to classify than pure Sepedi tweets

## Key findings
- Both models scored 0.45 accuracy on a balanced 3-class problem (negative/neutral/positive). Random guessing would score about 0.33.
- Positive sentiment was predicted most reliably, negative the least.
- Both models did noticeably better on code-switched tweets (~0.60-0.63 accuracy) than on pure Sepedi tweets (~0.31-0.33 accuracy). This suggests the models may be picking up on English sentiment words rather than genuinely understanding Sepedi sentiment.

## Known limitation
Some tweets have words joined together with no space (e.g. "lickenbro"), which simple tokenisation can't split correctly.

## Dataset
330 tweets (110 per sentiment class), sampled from the SAfriSenti Corpus.

Mabokela, K.R., Primus, M. and Celik, T. (2026). SAfriSenti-Corpus-Mini: A Mini Multilingual Sentiment Corpus for South African Under-Resourced Languages. GitHub repository. https://github.com/NLPforLRLsProjects/SAfriSenti-Corpus

## Concepts used
- Text cleaning and tokenisation
- TF-IDF
- Logistic Regression, Naive Bayes
- Accuracy, confusion matrix, classification report

## Files
- sepedi_sentiment_classifier.ipynb - main analysis
- sepedi_sentiment_balanced.csv - dataset
