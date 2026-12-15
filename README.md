# Cryptocurrency-Transaction-Analysis
A Python-based cryptocurrency transaction analysis project using Bitcoin blockchain data and Isolation Forest machine learning to identify unusual transaction patterns through data processing, feature engineering, anomaly detection, and visualisation.
# Project Overview
This project focuses on analysing Bitcoin cryptocurrency transactions using publicly available blockchain data and machine learning techniques. The system retrieves Bitcoin block information through the Blockchain.info API, processes transaction records using Python, performs feature engineering, and applies the Isolation Forest algorithm to identify unusual transaction patterns.

# Objectives
Retrieve Bitcoin blockchain transaction data.
Process and analyse transaction attributes.
Perform feature engineering.
Apply Isolation Forest for anomaly detection.
Visualise transaction patterns and detected anomalies.

# Technologies Used
Python
Google Colab
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Blockchain.info API

# Methodology
Fetch the latest Bitcoin block information.
Retrieve block transaction details.
Extract the first 100 transactions.
Create a structured transaction dataset.
Perform feature engineering.
Apply StandardScaler.
Implement Isolation Forest.
Identify and visualise anomalous transactions.
Generate a correlation heatmap.

# Model Results
Transactions analysed: 100
Anomalies detected: 5
Normal-labelled transactions: 95
Algorithm: Isolation Forest
Contamination parameter: 0.05

Note: Anomalies represent statistically unusual transactions identified by the model. They are not confirmed fraudulent transactions.

# How to Run
Download or clone this repository.
Open the Jupyter Notebook in Google Colab.
Run the notebook cells sequentially.
View the transaction analysis and anomaly detection results.

# Limitations
The current implementation analyses only 100 transactions.
No labelled ground-truth dataset is used.
Anomaly detection does not confirm fraudulent activity.
Data retrieval depends on the external API.

# Future Scope
Analyse larger transaction datasets.
Introduce labelled datasets for model evaluation.
Compare multiple anomaly detection algorithms.
Explore transaction network analysis.

# Project Domain: Artificial Intelligence / Blockchain Technology

# Author: Student Name: Rubee Keren L
