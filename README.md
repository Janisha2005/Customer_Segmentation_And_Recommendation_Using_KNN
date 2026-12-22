# Customer Segmentation and Product Recommendation

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/KMeans-Clustering-6C63FF?style=flat-square" alt="KMeans">
  <img src="https://img.shields.io/badge/KNN-Recommendation-228B22?style=flat-square" alt="KNN">
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
</p>


A data-science project that combines RFM-based customer segmentation with similarity-based product recommendations using e-commerce transaction data.

## Objectives

- Describe customer purchasing behaviour using Recency, Frequency, and Monetary (RFM) features.
- Group customers using KMeans clustering.
- Explore product recommendations based on similar customers using K-Nearest Neighbours (KNN).

## Dataset fields

The transaction data includes invoice number, stock code, product description, quantity, invoice date, unit price, customer ID, and country.

## Workflow

### 1. Data preparation and RFM features

- Inspect missing customer identifiers and transaction records.
- Handle returns or negative quantities according to the analysis rules.
- Calculate recency, frequency, and monetary value per customer.
- Scale the RFM features before clustering.

### 2. Customer segmentation

- Apply KMeans to the scaled RFM feature set.
- Use the notebook's cluster-selection analysis to assess the chosen number of groups.
- Profile clusters using their RFM characteristics.

### 3. Similarity-based recommendations

- Construct a customer–product interaction representation.
- Find similar customers using KNN with cosine distance.
- Recommend products present in similar customers' histories that are absent from the target customer's history.

## Technology

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, and Jupyter Notebook. The original project notes Streamlit as an optional interface; confirm an application file exists before describing this as a deployed app.

## Evaluation and limitations

A useful extension is to evaluate recommendations using a held-out interaction set with Precision@K or Recall@K. The notebook should be consulted for the actual results; no recommendation-quality score is asserted here. Recommendations may be affected by sparse interactions, cold-start users, and transaction-data quality.

## Author

Janisha S · [GitHub](https://github.com/Janisha2005) · [LinkedIn](https://www.linkedin.com/in/s-janisha) · [Portfolio](https://janisha2005.github.io/Janisha-S-Portfolio/)
