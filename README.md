# NLP in R – Sentiment Analysis Project

## 📌 Overview
This project demonstrates the use of **Natural Language Processing (NLP)** in **R** for **Sentiment Analysis**.  
We analyze a dataset of tweets and classify them into **positive, negative, or neutral sentiments** using a **Naive Bayes classifier**.

## ⚙️ Workflow
1. **Data preprocessing**  
   - Convert text to lowercase  
   - Remove punctuation, numbers, stopwords, and URLs  
   - Build a **corpus** (collection of tweets)  

2. **Feature extraction**  
   - Create a **Document-Term Matrix (DTM)**  
   - Apply sparsity reduction to remove rare words  

3. **Model building**  
   - Train **Naive Bayes model** with `e1071`  
   - Split data into **70% training / 30% testing**  

4. **Model evaluation**  
   - Confusion matrix and accuracy metrics using `caret`  

5. **Visualization**  
   - Generate a **Word Cloud** of frequent terms using `wordcloud` and `RColorBrewer`  

## 📊 Results
- **Accuracy**: ~53%  
- Performs best on **negative tweets**  
- Struggles with **neutral tweets**  
- Word Cloud highlights the most frequent terms in the dataset  

## 📷 Word Cloud
![Word Cloud](https://raw.githubusercontent.com/saiganeshgandi/NLP/main/wordcloud.png)

## 🚀 Future Work
- Use **TF-IDF features** instead of raw counts  
- Experiment with **SVM** and **Logistic Regression** models  
- Explore **n-grams** (bigrams/trigrams) for richer context  
- Handle special tokens (hashtags, mentions, emojis)  

## 🛠️ Tech Stack
- **R**  
- Libraries: `tm`, `stringr`, `e1071`, `caret`, `wordcloud`, `RColorBrewer`
