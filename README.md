# Google Play Store App & User Review Sentiment Analysis

An end-to-end **Data Analytics** and **Natural Language Processing (NLP)** project analyzing **10,000+ Google Play Store applications** and thousands of user reviews to uncover key drivers of app ratings, install volumes, pricing performance, and user sentiment.

---

## 📌 Problem Statement & Business Objective
With millions of mobile applications competing on the Google Play Store, app developers and product teams need data-backed insights into what drives high user ratings, organic installs, and positive user retention.

This project answers key product and market questions:
- Which app categories command the highest install share vs. highest user ratings?
- How do pricing models (**Free vs. Paid**), app size, content ratings, and update frequency impact user satisfaction?
- What themes and sentiment polarities emerge from raw user reviews, and how strongly do review sentiments correlate with numeric star ratings?

---

## 🏗️ System Architecture & Workflow

1. **Multi-Table Data Cleaning & Standardization:** Cleaned, standardized, and merged app metadata (`playstore_data.csv`) and user review logs (`user_reviews.csv`) using **Python (Pandas, NumPy)**—resolving missing values, duplicate entries, and string-formatted metrics (`10,000+` installs, `19M` file sizes, `$4.99` prices).
2. **Exploratory & Statistical Analysis:** Conducted univariate, bivariate, and multivariate correlation analyses across app categories, ratings, installs, app sizes, and pricing tiers.
3. **NLP Sentiment & Subjectivity Analysis:** Preprocessed unstructured user review text and analyzed **Sentiment Polarity** and **Sentiment Subjectivity** distributions across top app categories and pricing models.
4. **Data Visualization & Product Insights:** Built publication-ready visual charts using **Matplotlib** and **Seaborn** to translate statistical findings into clear app-launch and retention recommendations.

---

## 🛠️ Tech Stack
- **Languages & Data Manipulation:** Python, Pandas, NumPy
- **NLP & Statistical Analysis:** TextBlob / NLTK (Sentiment Polarity & Subjectivity), Statistical Correlation Testing
- **Data Visualization:** Matplotlib, Seaborn

---

## 📊 Key Results & Insights
- **Category & Rating Dynamics:** High-volume categories like *Games* and *Communication* lead total installs, while niche categories such as *Events*, *Education*, and *Books & Reference* maintain higher average user ratings.
- **Free vs. Paid Sentiment:** Paid apps demonstrated noticeably higher median sentiment polarity and fewer extreme negative reviews compared to ad-supported free apps, highlighting user sensitivity to intrusive ads.
- **Size & Rating Sweet Spot:** Applications sized between **10 MB and 40 MB** achieved an optimal balance between feature richness and high install/rating performance without penalizing storage-constrained users.

---

## 🚀 How to Run Locally

```bash
# 1. Clone the repository
git clone https://github.com
cd Play-Store-App-Review-Analysis

# 2. Install required dependencies
pip install pandas numpy matplotlib seaborn textblob nltk jupyter

# 3. Launch Jupyter Notebook
jupyter notebook
```

---

## 📁 Repository Structure
```text
├── data/                   # Dataset references (Play Store metadata & user reviews)
├── notebooks/              # Data cleaning, EDA & NLP sentiment analysis notebooks
├── README.md               # Project documentation
└── requirements.txt        # Python dependencies
```

---

## 👤 Author
**Abhisek Das**  
- **GitHub:** [@AbhisekPortfolio](https://github.com)  
- **LinkedIn:** [Abhisek Das](https://linkedin.com)  
  
