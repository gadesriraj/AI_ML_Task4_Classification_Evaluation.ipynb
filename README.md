# AI_ML_Task4_Classification_Evaluation.ipynb
# Classification Models, Evaluation Metrics & Handling Imbalanced Data

## 1. Objective

The objective of this project was to understand the fundamentals of binary classification and evaluate classification models using appropriate performance metrics. The project also focused on handling class imbalance and comparing multiple classification algorithms to select the most suitable model for prediction.

---

# 2. Dataset Description

The Breast Cancer Wisconsin Dataset from scikit-learn was used for this project.

### Target Classes

* **0 – Malignant**
* **1 – Benign**

The dataset contains multiple numerical features describing characteristics of breast cancer cells, which are used to classify whether a tumor is malignant or benign.

---

# 3. Data Preprocessing

### Train-Test Split

The dataset was divided into training and testing sets using an 80:20 ratio with stratification to preserve the original class distribution.

### Feature Scaling

StandardScaler was applied to normalize the feature values. Feature scaling improves the performance and convergence of classification algorithms such as Logistic Regression by bringing all features to a similar range.

---

# 4. Baseline Classification Model

A Logistic Regression classifier was trained as the baseline model.

The model learned the relationship between the input features and the target classes and generated predictions for the test dataset.

---

# 5. Model Evaluation

The model was evaluated using multiple classification metrics instead of relying solely on accuracy.

## Confusion Matrix

The confusion matrix summarizes prediction results into four categories:

* **True Positive (TP):** Correctly predicted positive class
* **True Negative (TN):** Correctly predicted negative class
* **False Positive (FP):** Incorrectly predicted positive class
* **False Negative (FN):** Incorrectly predicted negative class

The confusion matrix provides a detailed understanding of classification performance and different types of prediction errors.

---

## Classification Report

The classification report includes:

### Precision

Precision measures how many predicted positive instances are actually positive.

**Formula:**

Precision = TP / (TP + FP)

Higher precision indicates fewer false positive predictions.

---

### Recall

Recall measures how many actual positive instances are correctly identified.

**Formula:**

Recall = TP / (TP + FN)

Higher recall indicates fewer false negative predictions.

---

### F1-Score

F1-Score is the harmonic mean of Precision and Recall.

It provides a balanced evaluation when both false positives and false negatives are important.

---

# 6. ROC Curve & AUC Score

The Receiver Operating Characteristic (ROC) Curve was generated to evaluate the classification model across different decision thresholds.

The Area Under the Curve (AUC) represents the model's ability to distinguish between classes.

* AUC close to 1 indicates excellent classification performance.
* AUC close to 0.5 indicates random prediction.

ROC-AUC provides a more reliable evaluation metric than accuracy, especially for imbalanced datasets.

---

# 7. Handling Class Imbalance

To improve fairness in prediction, Logistic Regression was trained using:

**class_weight = "balanced"**

This technique automatically assigns higher importance to minority class samples during training.

Benefits include:

* Improved recall for minority class
* Reduced bias toward majority class
* Better overall classification performance

Handling class imbalance is an important industry practice because many real-world datasets contain significantly unequal class distributions.

---

# 8. Model Comparison

Two classification algorithms were evaluated:

### Logistic Regression

* Simple and interpretable
* Fast training
* Suitable for linearly separable data

### Decision Tree Classifier

* Captures non-linear relationships
* Easy to visualize
* More flexible but can overfit without proper tuning

Both models were compared using Accuracy, Precision, Recall, F1-Score, and ROC-AUC Score to identify the better-performing classifier.

---

# 9. Final Model Selection

The final model was selected based on:

* Confusion Matrix
* Precision
* Recall
* F1-Score
* ROC-AUC Score

Using multiple evaluation metrics provides a more scientific and reliable approach than selecting a model based only on accuracy.

---

# 10. Conclusion

This project provided practical experience in solving binary classification problems using machine learning. Logistic Regression and Decision Tree classifiers were successfully implemented and evaluated using multiple performance metrics.

The project demonstrated the importance of confusion matrix analysis, precision, recall, F1-score, ROC-AUC evaluation, and handling class imbalance for building reliable classification systems.

Through this task, a complete classification workflow was developed, including preprocessing, model training, evaluation, comparison, and scientific model selection. These concepts form the foundation of many real-world AI and machine learning applications such as medical diagnosis, fraud detection, spam filtering, and customer churn prediction.
