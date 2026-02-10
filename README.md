# Document-Classifier-using-Naive-Bayes-

Text Classification with Multinomial Naive Bayes
This repository contains a Python notebook demonstrating text classification using a Multinomial Naive Bayes model. The goal is to classify text snippets into predefined categories.

Project Overview
This project implements a basic text classification pipeline:

Data Loading: Loads synthetic text data from a CSV file.
Data Preprocessing: Splits the data into training and testing sets and converts text data into numerical features using CountVectorizer.
Model Training: Trains a Multinomial Naive Bayes classifier on the vectorized training data.
Model Evaluation: Evaluates the model's performance using accuracy and a confusion matrix.
Prediction: Demonstrates how to make predictions on new, unseen text.
Technologies Used
Python: Programming language.
pandas: For data manipulation and analysis.
scikit-learn: For machine learning tasks, including train_test_split, CountVectorizer, MultinomialNB, accuracy_score, confusion_matrix, and classification_report.
matplotlib: For plotting.
seaborn: For creating statistical graphics, specifically the confusion matrix heatmap.
Setup and Usage
To run this notebook:

Clone the repository (if hosted on GitHub).
Ensure you have the synthetic_text_data.csv file in the same directory as the notebook. This file should contain at least two columns: 'text' (for the input text) and 'label' (for the category).
Install necessary libraries: If you are in a new environment, you might need to install the required libraries:
pip install pandas scikit-learn matplotlib seaborn numpy
Open and run the Jupyter/Colab notebook: Execute the cells sequentially.
Example Results
The model achieved an accuracy of 88.24% on the test set. Here's an example prediction:

user_input = ("I love news")
prediction = model.predict(user_input_vectorized)
print(f"The input belongs to'{prediction[0]}' category.")
Output:

The input belongs to'Entertainment' category.
Confusion Matrix
A heatmap visualization of the confusion matrix helps to understand the model's performance across different classes:

Confusion Matrix Heatmap

