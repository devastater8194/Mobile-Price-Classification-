Mobile Price Range Prediction

This project implements an end-to-end machine learning pipeline to predict the price range of mobile phones based on hardware specifications such as RAM, battery power, screen size, and connectivity features.

A Random Forest classifier is trained on the Kaggle Mobile Price Classification dataset, validated using cross-validation, and optimized through targeted hyperparameter tuning. The final model is serialized for reuse and generates predictions on unseen test data.

  Key Highlights

Data preprocessing and feature selection

Random Forest classification with cross-validation

Hyperparameter tuning for improved generalization

Feature importance analysis

Model saving using joblib

 Tech Stack

Python, Pandas, NumPy, Scikit-learn
