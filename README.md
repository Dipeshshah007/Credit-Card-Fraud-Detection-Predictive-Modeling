🚀 Credit Card Fraud Detection – Predictive Modeling

📌 Project Overview
Financial fraud is one of the most critical challenges in the banking and fintech industry. Fraudulent credit card transactions cause billions of dollars in losses annually.
In this project, I developed a machine learning-based fraud detection system using the publicly available credit card transaction dataset. The goal was to accurately classify fraudulent transactions while minimizing false positives — a critical requirement in real-world financial systems.

This project demonstrates expertise in:

Imbalanced dataset handling
Feature scaling & preprocessing
Supervised classification models
Model evaluation using precision-recall tradeoffs
Fraud detection & anomaly modeling

📊 Dataset Information

Dataset Name: creditcard.csv
Transactions made by European cardholders
Highly imbalanced dataset
Fraudulent transactions represent a very small percentage of total transactions

Key Features:
Time – Time elapsed between transactions
Amount – Transaction amount
V1 – V28 – PCA-transformed features (confidentiality preserved)
Class – Target variable
0 → Legitimate
1 → Fraudulent

🧠 Problem Statement

Given the extreme class imbalance, traditional accuracy is not a reliable metric. The objective is to:
Detect fraudulent transactions effectively
Maximize recall (catch fraud cases)
Maintain precision to reduce false alarms
Optimize F1-score & ROC-AUC

⚙️ Technical Stack

Python
Pandas
NumPy
Matplotlib / Seaborn
Scikit-learn
Jupyter Notebook & Google Colab

▶️ How to Run the Notebook
1. Clone the Repository
git clone https://github.com/your-username/Credit-Card-Fraud-Detection.git

2. Install Dependencies
pip install numpy pandas matplotlib seaborn

3. Run the Notebook
jupyter notebook Credit_Card_Fraud_Detection_Predictive_Models.ipynb
