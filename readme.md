# Natural Language Processing with Disaster Tweets

## Kaggle Competition Project

This project focuses on classifying tweets related to real disasters using Natural Language Processing (NLP), Machine Learning, and Transformer-based Deep Learning models.

The project is based on the Kaggle competition:

https://www.kaggle.com/competitions/nlp-getting-started

---

# Project Overview

Social media platforms like Twitter play a major role during emergencies and natural disasters. Millions of users post real-time information related to floods, earthquakes, fires, storms, accidents, and rescue operations.

However, not every tweet containing disaster-related words actually refers to a real disaster. Many tweets use such words metaphorically or humorously.

This project aims to build an intelligent NLP classification system capable of automatically identifying whether a tweet refers to a real disaster or not.

---

# Problem Statement

The objective of this project is to classify tweets into:

- `1` → Real Disaster Tweet
- `0` → Non-Disaster Tweet

The challenge lies in understanding the contextual meaning of words because disaster-related terms are often used figuratively.

---

# Dataset Information

The dataset contains approximately 10,000 tweets manually labeled as disaster or non-disaster tweets.

## Dataset Files

| File Name               | Description                                   |
| ----------------------- | --------------------------------------------- |
| `train.csv`             | Training dataset containing tweets and labels |
| `test.csv`              | Testing dataset without labels                |
| `sample_submission.csv` | Sample submission format                      |

---

## Dataset Columns

| Column     | Description                      |
| ---------- | -------------------------------- |
| `id`       | Unique identifier for each tweet |
| `text`     | Actual tweet content             |
| `keyword`  | Disaster-related keyword         |
| `location` | Tweet location                   |
| `target`   | Disaster label                   |

---

# Technologies Used

| Technology                | Purpose                       |
| ------------------------- | ----------------------------- |
| Python                    | Programming Language          |
| Pandas                    | Data Manipulation             |
| NumPy                     | Numerical Computation         |
| Matplotlib                | Data Visualization            |
| Seaborn                   | Statistical Visualization     |
| Scikit-learn              | Machine Learning              |
| TensorFlow / PyTorch      | Deep Learning                 |
| Hugging Face Transformers | Transformer Models            |
| NLTK                      | NLP Processing                |
| Kaggle Notebook           | Cloud Development Environment |

---

# Project Workflow

## 1. Data Collection

- Load dataset using Pandas
- Explore dataset structure
- Handle missing values

---

## 2. Exploratory Data Analysis (EDA)

Performed analyses include:

- Target distribution analysis
- Tweet length analysis
- Word frequency analysis
- WordCloud visualization
- Missing value analysis

---

## 3. Text Preprocessing

The following preprocessing techniques are applied:

- Lowercase conversion
- URL removal
- HTML tag removal
- Punctuation removal
- Extra whitespace removal

---

## 4. Feature Engineering

Text data is converted into numerical vectors using TF-IDF vectorization.

### TF-IDF Formula

```math
TF-IDF(t,d)=TF(t,d)\times IDF(t)
```

Feature extraction methods used:

- Word-level TF-IDF
- Character-level TF-IDF
- N-gram Features

---

# Machine Learning Models

The following Machine Learning models were implemented:

- Logistic Regression
- Linear SVM
- Naive Bayes

---

# Transformer Models

Advanced Transformer architectures used:

- DistilBERT
- BERT
- RoBERTa

---

# Evaluation Metric

The competition primarily uses the F1-score metric.

## F1-Score Formula

```math
F1=2\times\frac{Precision\times Recall}{Precision+Recall}
```

Additional metrics used:

- Accuracy
- Precision
- Recall
- Confusion Matrix

---

# Model Performance

| Model               | Expected Score |
| ------------------- | -------------- |
| Logistic Regression | 0.79 – 0.82    |
| Linear SVM          | 0.82 – 0.85    |
| DistilBERT          | 0.84 – 0.89    |
| RoBERTa             | 0.88 – 0.91    |

---

# Installation

Clone the repository:

```bash
git clone https://github.com/ShivamMathtech/kagg_nlp_disaster_hakatho
```

Move into the project directory:

```bash
cd disaster-tweets-nlp
```

Install required libraries:

```bash
pip install -r requirements.txt
```

---

# Running the Project

## Kaggle Notebook

1. Open Kaggle Notebook
2. Add competition dataset
3. Enable GPU accelerator
4. Run notebook cells sequentially

---

## Local Environment

Run Jupyter Notebook:

```bash
jupyter notebook
```

---

# Submission Format

```csv
id,target
0,0
2,1
3,0
4,1
```

---

# Results

The project successfully classifies disaster-related tweets using Machine Learning and Transformer-based models.

Transformer models significantly outperform traditional Machine Learning models and achieve higher leaderboard scores.

---

# Future Scope

Future improvements may include:

- Real-time disaster tweet monitoring system
- Multi-language tweet classification
- Integration with emergency response systems
- Deployment using Flask or FastAPI
- Fine-tuning large language models

---

# Conclusion

This project demonstrates the application of Natural Language Processing techniques for solving a real-world text classification problem.

The workflow includes:

- Data preprocessing
- Exploratory Data Analysis
- Feature engineering
- Machine Learning
- Transformer-based Deep Learning
- Model evaluation and submission generation

The project provides practical exposure to modern NLP workflows widely used in industry and research.

---

# References

1. Kaggle Competition  
   https://www.kaggle.com/competitions/nlp-getting-started

2. Scikit-learn Documentation  
   https://scikit-learn.org

3. Hugging Face Transformers  
   https://huggingface.co/docs/transformers

4. TensorFlow Documentation  
   https://www.tensorflow.org

5. PyTorch Documentation  
   https://pytorch.org

```

```
