Malicious URL Detection using Machine Learning

A Machine Learning-based cybersecurity project that detects whether a URL is benign or malicious using feature extraction and classification algorithms.
This project demonstrates how ML can be applied to real-world cybersecurity problems such as phishing detection, malware distribution prevention, and safe browsing.

🚀 Project Overview
Malicious URLs are widely used in:
Phishing attacks
Malware distribution
Data theft
Fake login pages

This project builds a classification model that analyzes URL patterns and predicts whether a URL is:
✅ Legitimate (Safe)
❌ Malicious (Phishing/Spam)
🧠 Key Features
URL feature extraction (length, symbols, patterns, etc.)
Data preprocessing & cleaning
Training multiple ML models
Model evaluation & comparison
Prediction system for new URLs

🛠️ Tech Stack
Category	Tools Used
Language	Python
ML Libraries	Scikit-learn
Data Handling	Pandas, NumPy
Visualization	Matplotlib, Seaborn
Notebook	Jupyter Notebook

📊 Machine Learning Models Used
Logistic Regression
Decision Tree
Random Forest
Support Vector Machine (SVM)

⚙️ Installation
1. Clone the Repository
git clone https://github.com/baladitya142857/Detecting-Malicious-URL-With-Machine-Learning-In-Python
cd malicious-url-detector
2. Install Dependencies
pip install numpy pandas scikit-learn matplotlib seaborn
3. Run the Notebook
jupyter notebook

Open:
Detecting Malicious URL With Machine Learning In Python.ipynb
📂 Project Structure
malicious-url-detector/
│── Detecting Malicious URL With Machine Learning In Python.ipynb
│── dataset.csv
│── README.md

🔬 Workflow
Data Collection
Dataset of URLs labeled as malicious or safe
Feature Extraction
URL length
Presence of special characters (@, -, _)
Number of dots
Use of HTTPS
Suspicious keywords
Data Preprocessing
Cleaning missing values
Encoding labels
Model Training
Train multiple ML models
Evaluation
Accuracy, precision, recall
Confusion matrix
Prediction
Input new URL → Get prediction
