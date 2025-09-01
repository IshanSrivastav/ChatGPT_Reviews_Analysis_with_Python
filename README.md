# 📊 ChatGPT Reviews Analysis with Python

Analyze thousands of user reviews for ChatGPT using Python to uncover key insights into user sentiment, satisfaction, and common issues.

This project applies NLP and data visualization techniques to explore what users love, dislike, or expect from ChatGPT.

---

## 🔍 Features

- ✅ **Sentiment Analysis**  
  Classifies reviews into Positive, Neutral, or Negative using TextBlob sentiment scores.

- 🧠 **Phrase Extraction**  
  Identifies the most common 2-3 word phrases (n-grams) in both positive and negative reviews using `CountVectorizer`.

- ⚠️ **Problem Grouping**  
  Groups negative feedback into broader issue categories like "Incorrect Answers", "App Performance", and "Feature Problems".

- 📈 **Sentiment Trends Over Time**  
  Visualizes how sentiment changes monthly using line plots.

- 💬 **Net Promoter Score (NPS)**  
  Calculates NPS from user ratings (1–5 stars) to gauge overall satisfaction and loyalty.

---

## 🛠️ Technologies Used

- Python 🐍
- Pandas
- Plotly
- Scikit-learn
- TextBlob (for sentiment polarity)
- Jupyter Notebook/Google Colab

---

## 📁 Files in This Repository

| File Name                                | Description                              |
|------------------------------------------|------------------------------------------|
| `ChatGPT_Reviews_Analysis_with_Python.ipynb` | Main notebook containing all analysis and visualizations |
| `README.md`                              | Project overview and instructions        |

---

## 📊 Insights You’ll Discover

Most users describe ChatGPT as an “amazing app” or “useful tool”

Top complaints include app crashes, incorrect answers, and missing features

Monthly sentiment trends show how user perception changes over time

Final NPS score indicates overall user satisfaction level

## 🙌 Acknowledgments

TextBlob for sentiment analysis

Plotly for interactive visualizations

OpenAI for ChatGPT (the subject of the reviews)
