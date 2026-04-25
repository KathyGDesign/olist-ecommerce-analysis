# Olist Brazilian E-Commerce — End-to-End Data Analysis Project

## Overview
An end-to-end data analysis project on the 
[Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce),
covering exploratory data analysis, RFM customer segmentation, 
NLP sentiment analysis, machine learning, and Power BI dashboards.
The presentation is in Spanish, reflecting the language of the target business environment.

## Key Finding
Standard churn analysis was not applicable to this dataset due to 
Olist's ~3% repurchase rate — nearly all customers buy only once, 
making churn labels meaningless (99.4% churn rate).

The project pivoted to **high-value order prediction**, and through 
multiple iterations discovered that `price` and `freight_value` 
caused near-leakage (AUC inflated to 0.95). After removing these 
features, the final model achieved an honest **AUC of 0.769**, 
using only payment behaviour, product category, and logistics features.

## Project Structure 

| Notebook | Description | 
|----------|-------------|
|Notebooks/01_data cleaning | Data cleaning and integration of 6 source tables   |
|Notebooks/02_eda | Exploratory data analysis across 6 dimensions |
|Notebooks/03_rfm  | RFM scoring, customer segmentation |
|Notebooks/04_nlp_sentiment | Sentiment analysis on Portuguese reviews (NLTK) |
|Notebooks/05_xgboost_highvalue_experiments| Modelling experiments — 5 iterative attempts, leakage detection process  |
|Notebooks/06_xgboost_highvalue_final | Final clean model — XGBoost classifier, AUC 0.77  |

Other files:
 - `requirements.txt` — Python dependencies
 - `Olist_ecommerce_2017-2018.pdf ` — Project presentation (in Spanish) 

## Machine Learning — High-Value Order Prediction
- **Target**: Orders above median payment value (108 BRL) → binary classification
- **Features**: payment installments, payment type, product category, 
  delivery time, customer state, time features
- **Model**: XGBoost (n_estimators=300, max_depth=4, learning_rate=0.05)
- **Result**: AUC-ROC 0.7687, 5-Fold CV AUC 0.7649 ± 0.0034 

## Power BI Dashboard
6-page interactive dashboard:
- [ ] Page 1:Resumen Ejecutivo 
- [ ] Page 2: Visión General de Pedidos 
- [ ] Page 3: Análisis de Logística 
- [ ] Page 4: Voz del Cliente 
- [ ] Page 5: Segmentación RFM de Clientes 
- [ ] Page 6: Perfil del Cliente de Alto Valor 

## Tools & Libraries
- Python 3.x, Pandas, NumPy, Scikit-learn, XGBoost
- NLTK (Portuguese NLP)
- Matplotlib, Seaborn, WordCloud
- Power BI Desktop

## Dataset
[Olist Brazilian E-Commerce](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
— 115,000+ orders, 2016–2018

## Author
KathyGDesign 
[LinkedIn](https://www.linkedin.com/in/chunqian-chai-b376a42/) 
