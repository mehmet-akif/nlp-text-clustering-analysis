# NLP Text Clustering and Similarity Analysis

## Overview

This project applies **Natural Language Processing (NLP)** techniques to perform **text preprocessing, feature extraction, and clustering** on textual data.  
The main objective is to explore **semantic similarity** between text documents using various representations such as **TF-IDF**, **Bag of Words (BoW)**, and **Word2Vec**.

The project showcases practical applications of text cleaning, tokenization, lemmatization, and unsupervised learning techniques for grouping similar documents based on their linguistic content.

---

## Table of Contents
- [Concept](#concept)
- [Methodology](#methodology)
- [Results](#results)
- [Technologies Used](#technologies-used)
- [Usage](#usage)

---

## Concept

Text clustering aims to automatically group documents that share similar topics or semantics.  
This project demonstrates the use of text preprocessing and vectorization techniques to analyze and visualize word similarities using Python’s NLP ecosystem.

Key NLP components explored:
- Tokenization and stopword removal  
- Stemming and Lemmatization  
- Feature extraction with **TF**, **TF-IDF**, and **BoW**  
- Clustering with **K-Means** and **Agglomerative Clustering**  
- Visualization via **WordCloud** and **2D projection plots**

---

## Methodology

1. **Text Preprocessing**
   - Tokenized raw text into individual words.
   - Removed punctuation, stopwords, and special characters.
   - Applied stemming and lemmatization for text normalization.

2. **Feature Extraction**
   - Converted text data into numerical form using:
     - **Bag of Words (BoW)**  
     - **Term Frequency (TF)**  
     - **TF-IDF (Term Frequency–Inverse Document Frequency)**  
     - **Word2Vec embeddings**

3. **Clustering**
   - Implemented **K-Means** and **Agglomerative Clustering** on TF-IDF and Word2Vec features.
   - Evaluated clusters using Silhouette Score.

4. **Visualization**
   - Generated **WordClouds** for common keywords.  
   - Used dimensionality reduction (PCA/t-SNE) for 2D cluster plotting.

---

## Results

- Achieved clear topic separation using **TF-IDF + K-Means** with silhouette scores around **0.45–0.52**.
- **Word2Vec** embeddings provided smoother semantic groupings for longer sentences.  
- WordClouds visually highlighted dominant terms per cluster.  
- Demonstrated pipeline flexibility to work with any textual dataset.

*(All visualizations and results are displayed directly in the notebook.)*

---

## Technologies Used

- **Language:** Python 3.9+  
- **Libraries:**
  - NLTK
  - Scikit-learn
  - Gensim
  - Pandas / NumPy
  - Matplotlib / Seaborn
  - WordCloud
- **Tools:**
  - Jupyter Notebook

---

## Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/mehmet-akif/nlp-text-clustering-analysis.git
   cd nlp-text-clustering-analysis
   ```

2. Install dependencies:
   ```bash
   pip install nltk gensim pandas numpy matplotlib seaborn scikit-learn wordcloud
   ```

3. Launch the notebook:
   ```bash
   jupyter notebook Lab09-AKIF-SIPAHI.ipynb
   ```

4. Run all cells to:
   - Preprocess text  
   - Generate TF-IDF and Word2Vec representations  
   - Perform K-Means and Agglomerative clustering  
   - Visualize results with WordCloud and PCA

---


## License

© 2025 Mehmet Akif Sipahi. All rights reserved.  
This project is shared for educational and portfolio demonstration purposes only.  
Reproduction, redistribution, or submission of this material for academic credit is strictly prohibited.
