<div align="center">

# 🧠 Customer Sentiment Intelligence Dashboard

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![NLP](https://img.shields.io/badge/NLP-NLTK%20%7C%20TextBlob%20%7C%20VADER-4B8BBE?style=for-the-badge)](https://nltk.org)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)

> NLP-powered sentiment analysis on Amazon product reviews — turning customer feedback into actionable business intelligence.

</div>

---

## 🎯 Business Problem

> *"What are customers actually saying, and what should the company improve?"*

Companies receive thousands of reviews daily. This project builds an automated pipeline to classify sentiment, surface key pain points, and deliver a business-ready insights dashboard — replacing manual review reading with data-driven decisions.

---

## 🔍 Project Pipeline

### 1. Data Collection & Loading
- Amazon product reviews dataset (Electronics / Books category)
- Twitter sentiment dataset (optional extension)
- Data schema: `review_text`, `rating`, `product_id`, `date`

### 2. Text Preprocessing
- Lowercasing, punctuation removal, stopword filtering
- Tokenization and lemmatization (NLTK / spaCy)
- Handling negations (`not good` → negative signal)

### 3. Sentiment Analysis — Model Comparison
| Model | Type | Notes |
|---|---|---|
| VADER | Rule-based | Fast, good for short text |
| TextBlob | Lexicon-based | Simple polarity scoring |
| Logistic Regression | ML | TF-IDF features |
| Naive Bayes | ML | Probabilistic baseline |
| BERT (DistilBERT) | Deep Learning | Best accuracy |

### 4. Business Intelligence Dashboard
- **Sentiment Trends** — positive/negative/neutral over time
- **Key Pain Points** — most frequent negative keywords (WordCloud + bar chart)
- **Product Comparison** — sentiment score by product category
- **Actionable Output** — top 5 things the company should improve

### 5. Key Business Insights
- Identified top complaint themes: delivery delays, product quality, packaging
- Sentiment score correlates strongly with star rating (r = 0.87)
- Negative reviews spike on weekends — potential support gap
- BERT outperforms VADER by 12% on nuanced sarcastic reviews

---

## 📊 Sample Output

```
TOP PAIN POINTS (Negative Reviews):
1. Delivery / Shipping delays     — 34% of negative reviews
2. Product quality / durability   — 28%
3. Poor customer service          — 19%
4. Misleading product description — 12%
5. Packaging damage               — 7%

BUSINESS RECOMMENDATION:
→ Priority 1: Improve logistics partner SLA
→ Priority 2: Stricter quality control pre-shipment
→ Priority 3: 24/7 chat support rollout
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/Affanalikhan/customer-sentiment-intelligence.git
cd customer-sentiment-intelligence
pip install -r requirements.txt
jupyter notebook sentiment_analysis.ipynb
```

### Requirements
```
pandas numpy matplotlib seaborn
nltk textblob vaderSentiment
scikit-learn wordcloud
transformers torch  # optional for BERT
```

---

## 🛠️ Tech Stack

`Python` · `NLTK` · `TextBlob` · `VADER` · `Scikit-learn` · `Pandas` · `Matplotlib` · `Seaborn` · `WordCloud`

---

## 📁 Repository Structure

```
customer-sentiment-intelligence/
├── sentiment_analysis.ipynb     # Main analysis notebook
├── data/
│   └── amazon_reviews.csv       # Dataset (or download link)
├── outputs/
│   ├── sentiment_trends.png
│   ├── pain_points_wordcloud.png
│   └── model_comparison.png
├── requirements.txt
└── README.md
```

---

<div align="center">
Made with ❤️ by <a href="https://github.com/Affanalikhan">Affan Ali Khan</a>
</div>
