# 🎗️ Breast Cancer Classification using Random Forest

This project focuses on classifying **breast cancer tumors as malignant or benign** using the **Breast Cancer Wisconsin (Diagnostic) dataset**. A **Random Forest Classifier** was developed, optimized with **GridSearchCV**, and evaluated using multiple classification metrics.

## 🚀 Project Highlights

* Performed data preprocessing and verified the dataset for missing values and duplicates.
* Built a baseline **Random Forest** classification model.
* Optimized the model using **GridSearchCV** with different scoring metrics (`accuracy` and `roc_auc`).
* Compared model performance using **Accuracy, Precision, Recall, F1-Score, ROC-AUC, Confusion Matrix, and ROC Curve**.
* Analyzed feature importance to identify the most influential predictors.

## 📊 Results

* **Best Model:** Random Forest tuned with **GridSearchCV (Accuracy Scoring)**.
* **Accuracy:** **97.4%**
* **ROC-AUC:** **0.997**
* Achieved excellent classification performance with very few false positives and false negatives.

## 🔍 Key Insights

* Hyperparameter tuning improved the baseline model's performance.
* The most important predictive features included **worst concave points, mean concavity, worst area, mean concave points, and worst radius**.
* The ROC curve demonstrated excellent class separation, indicating strong predictive capability.

## 🛠️ Technologies Used

* Python
* Pandas & NumPy
* Scikit-learn
* Random Forest Classifier
* GridSearchCV
* Matplotlib & Seaborn

## 🎯 Conclusion

This project demonstrates a complete **machine learning classification pipeline**, including **data preprocessing, model training, hyperparameter tuning, evaluation, and model interpretability**. The optimized Random Forest model achieved high accuracy and reliability, making it a strong solution for breast cancer diagnosis prediction.
