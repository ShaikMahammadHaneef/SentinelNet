🚨 SentinelNet – Intrusion Detection System using Machine Learning

Infosys Springboard Internship Project

📌 Overview

SentinelNet is a Machine Learning–based Intrusion Detection System (IDS) developed as part of the Infosys Springboard Internship Program.
The project focuses on analyzing network traffic data to detect malicious activities such as DoS, Probe, R2L, and U2R attacks, enabling early threat identification in cybersecurity systems.

This project was implemented under the internship task infosys_intern_tasks, emphasizing real-world data analysis, model training, and deployment readiness.

🎯 Objectives

Analyze large-scale network traffic datasets

Perform Exploratory Data Analysis (EDA) to understand attack patterns

Build and evaluate Machine Learning models for intrusion detection

Deploy a Streamlit-based interactive application for predictions

Follow industry-standard project structuring and version control practices

🧠 Problem Statement

Traditional rule-based intrusion detection systems fail to adapt to evolving cyber threats.
This project addresses that gap by using Machine Learning techniques to automatically learn patterns from network data and accurately classify traffic as normal or malicious.

📊 Dataset Description

Datasets Used:

KDD / CIC-IDS network traffic datasets

Data Type:

Structured tabular network flow data

Features:

Packet statistics

Protocol information

Traffic behavior indicators

⚠️ Note:
Due to size constraints and best practices, raw datasets are not uploaded to GitHub.
They can be downloaded from public repositories and processed using the provided notebooks.

🔍 Data Analysis (EDA)

Exploratory analysis includes:

Missing value analysis

Feature distribution analysis

Attack vs normal traffic comparison

Correlation analysis for feature selection

Dimensionality reduction using PCA

EDA is implemented in:

EDA.ipynb

⚙️ Machine Learning Pipeline

Data Cleaning & Preprocessing

Feature Selection

Feature Scaling

Dimensionality Reduction (PCA)

Model Training

Model Evaluation

Prediction & Visualization

🤖 Models Used

Random Forest Classifier

Support Vector Machine (SVM)

Other comparative ML models

Performance is evaluated using:

Accuracy

Precision

Recall

F1-score

🖥️ Application Interface

A Streamlit web application is developed to:

Load trained models

Accept network traffic inputs

Predict intrusion type in real time

Display results in a user-friendly format

🛠️ Tech Stack

Programming Language: Python

Libraries:

NumPy

Pandas

Scikit-learn

Matplotlib / Seaborn

Streamlit

Tools:

VS Code

Git & GitHub

📁 Project Structure

SentinelNet/
│
├── EDA.ipynb
├── cic-ids.ipynb
├── main.ipynb
├── streamlit_app.py
├── requirements.txt
├── feature_names.json
├── selected_features.json
├── model_summary.csv
├── README.md

🚀 How to Run the Project
pip install -r requirements.txt
streamlit run streamlit_app.py

🧪 Internship Context

This project was developed as part of the
Infosys Springboard Internship – Machine Learning Track,
fulfilling the requirements of hands-on data analysis, model development, and deployment exposure.

✅ Key Learnings

Real-world ML pipeline design

Handling large cybersecurity datasets

Model evaluation and comparison

Clean project structuring for industry use

Version control best practices

👨‍💻 Author

Haneef
B.Tech – Computer Science (Data Science)
Infosys Springboard Intern

📌 Disclaimer

This project is for educational and internship purposes only.
Datasets and models are used strictly for learning and demonstration.