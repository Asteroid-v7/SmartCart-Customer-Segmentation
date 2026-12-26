# SmartCart – Customer Segmentation System

## Problem Statement
SmartCart, an e-commerce platform, uses the same marketing strategy for all customers. 
This project groups customers by demographics and purchasing behaviour to support 
personalised marketing and retention.

## Dataset
2,240 customer records with 22 attributes: demographics, spending, purchase channels, 
website activity and response.

## Approach
- Missing value imputation, feature engineering and outlier removal
- EDA with pair plots and a correlation heatmap
- One-hot encoding, standard scaling and PCA (3 components)
- Elbow method and Silhouette Score to explore the number of clusters
- K-Means and Agglomerative Clustering with 4 clusters

## Customer Segments (Agglomerative)
- Lower-spending customers living with a partner
- High-spending customers living with a partner
- Lower-spending customers living alone
- High-spending customers living alone, with the highest campaign response

## Tools
Python, Pandas, Matplotlib, Seaborn, Scikit-learn, Kneed