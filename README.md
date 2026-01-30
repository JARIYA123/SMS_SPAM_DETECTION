# SMS_SPAM_DETECTION_USING_KNN
# 📌 Project Overview

This project implements a Spam Detection system using the K-Nearest Neighbors (KNN) algorithm.
The goal is to classify SMS messages as Spam or Ham (Not Spam) using Natural Language Processing (NLP) techniques and machine learning.
# 📊 Dataset

Dataset Name: SMS Spam Collection Dataset ,
Source: Kaggle dataset ,
Total Messages: 5,572 ,
Classes:Ham → Not Spam ,Spam → Spam messages .
| Column  | Description      |
| ------- | ---------------- |
| label   | spam / ham       |
| message | SMS text content |
# 🛠️ Technologies Used

Python ,
Pandas ,
NumPy ,
Scikit-learn ,
Matplotlib.
# 🧠 Machine Learning Approach

Data loading and cleaning ,
Label encoding (Ham → 0, Spam → 1) ,
Text vectorization using TF-IDF ,
Train-test split ,
Model training using KNN classifier ,
Model evaluation using: Accuracy,Precision,Recall,F1-score,Confusion Matrix .
# ⚙️ Model Details

Algorithm: K-Nearest Neighbors (KNN) ,
Number of Neighbors: 5 ,
Distance Metric: Cosine similarity ,
Vectorization: TF-IDF (max_features = 3000).
# 📈 Results

Achieved accuracy of approximately 93–95% .
Confusion matrix used to analyze false positives and false negatives .
Model performs reasonably well for a distance-based classifier .
# 📊 Confusion Matrix

The confusion matrix helps understand:
Correctly classified spam messages ,
Spam messages incorrectly classified as ham (false negatives) ,
Ham messages incorrectly classified as spam (false positives) .
# 📂 Project Structure

Spam-Detection-KNN/
│
├── spam_detection_knn.ipynb
├── spam.csv
├── README.md
# ❗ Limitations

1. KNN is computationally expensive for large datasets .
2. Requires high memory usage .
3. Slower compared to Naive Bayes or Logistic Regression for text classification .
# 🔮 Future Improvements

1. Implement Naive Bayes classifier .
2. Compare with Logistic Regression .
3. Hyperparameter tuning for KNN .
4. Deploy as a web application .
# 📌 Conclusion

This project demonstrates how traditional machine learning algorithms like KNN can be applied to text classification problems using NLP techniques such as TF-IDF.



