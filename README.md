# News Headlines Text Mining & Clustering

## Overview

This project analyzes and clusters news headlines using Natural Language Processing (NLP) and machine learning techniques. The goal is to clean text data, extract useful features, and group similar headlines using clustering algorithms.

## Methods

* **Text Cleaning:** Convert text to lowercase, remove punctuation, and remove stopwords.
* **Feature Engineering:** Generate features such as word count, character count, stopword count, and headline length.
* **Clustering:** Apply K-Means clustering after scaling features with StandardScaler.
* **Dimensionality Reduction:** Use PCA to visualize clusters in two dimensions.
* **Visualization:** Word clouds, heatmaps, scatter plots, histograms, violin plots, and confusion matrix.

## Dataset

The dataset contains news headlines and their categories stored in JSON format.

Fields in dataset:

* **headline:** Text of the news headline
* **category:** Category of the news article (e.g., Politics, Sports, World News)

## Preprocessing

* Remove rows with missing headlines or categories
* Clean text data
* Generate additional features such as word count and headline length

## Technologies

Python, NLTK, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, WordCloud
