# Bank Customer Churn Prediction

This project predicts whether a bank customer will leave (churn) using machine learning and deep learning models. The goal is to analyze customer data and build models that help banks identify at-risk customers.

## Tech Stack
- Python  
- TensorFlow, Keras  
- scikit-learn  
- NumPy, Pandas, Matplotlib  

## Models Used
- K-Nearest Neighbors (KNN)  
- Logistic Regression  
- Support Vector Machine (SVM)  
- Decision Tree  
- Random Forest  
- Neural Network (Deep Learning)

## Dataset
- 10,000 bank customer records  
- Features include demographics, account details, and activity information  

## Key Steps
- Data preprocessing and feature engineering  
- Label encoding for categorical variables (Geography, Gender)  
- Feature scaling using StandardScaler  
- Hyperparameter tuning for model performance  
- Training and evaluation of multiple ML models  
- Deep neural network built using TensorFlow/Keras  
- Model saving using Pickle  

## Results (Accuracy)
- Random Forest: 87%  
- Neural Network: 86%  
- SVM: 85.75%  
- KNN: 84.5%  
- Logistic Regression: 81.5%  
- Decision Tree: 78.6%  

## Neural Network Details
- Architecture: 10 → 15 → 12 → 10 → 5 → 1  
- Dropout: 0.5  
- Training: 107 epochs with early stopping  

## Objective
To build a predictive system that helps banks identify customers likely to churn and support better retention strategies.
