
Intrusion Detection System using IDS2018 Dataset
Project Overview

This project focuses on building an Intrusion Detection System (IDS) using machine learning techniques on the IDS2018 dataset. The goal is to classify network traffic as Benign or Attack and improve cybersecurity detection capabilities.

Dataset
Name: IDS 2018 Intrusion CSVs (CSE-CIC-IDS2018)
Source: Kaggle
Contains real-world network traffic data with multiple attack types.

Features of the Project
Data Cleaning & Preprocessing
Feature Engineering
Handling Missing & Infinite Values
Label Encoding (Binary + Multi-class)
Model Training using Machine Learning
Performance Evaluation

Technologies Used
Python
Pandas
NumPy
Scikit-learn
Matplotlib

Workflow
Data Collection
Dataset downloaded using Kaggle API
Data Preprocessing
Removed unnecessary columns (IP, Ports, Timestamp)
Converted features to numeric
Handled missing and infinite values
Removed zero-variance features
Feature Engineering
Created binary labels (Benign vs Attack)
Created multi-class labels
Model Training
Train/Test Split
Feature Scaling
Random Forest Classifier
Evaluation
Accuracy Score
Classification Report
Confusion Matrix

Results
Successfully classified network traffic into Benign and Attack
Achieved high accuracy using Random Forest model
Visualized performance using confusion matrix
