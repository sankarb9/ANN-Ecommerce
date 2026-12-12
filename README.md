# E-Commerce Customer Churn Prediction Using ANN

## 1. Project Overview

This project focuses on predicting customer churn in an e-commerce business using an Artificial Neural Network (ANN). It analyzes customer demographics, purchasing behavior, website engagement, payment preferences, and other behavioral attributes to identify customers who are likely to stop using the platform.

The model uses TensorFlow/Keras to learn patterns from historical customer data and classify customers into churn and non-churn categories.

## 2. Project Objectives

- Predict whether a customer is likely to churn.
- Analyze customer behavior and engagement patterns.
- Identify important features influencing customer churn.
- Apply deep learning techniques to customer retention analysis.
- Support data-driven customer retention strategies.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Preprocessing and evaluation |
| TensorFlow/Keras | ANN model development |

## 4. Dataset Description

**Dataset:** E-Commerce Dataset (`eCommerce-dataset.csv`)

The dataset contains customer-related information, including:

- Age, Gender, Country and City
- Session Duration and Pages Per Session
- Wishlist Items
- Payment Method Diversity
- Customer Service Calls
- Email Open Rate
- Returns Rate
- Discount Usage Rate
- Product Reviews Written
- Social Media Engagement
- Mobile App Usage
- Credit Balance
- Churned (Target Variable)

## 5. Data Preprocessing

The following preprocessing techniques were implemented:

1. **Missing Value Handling:** Removed rows with missing essential attributes and imputed other missing values using mean or default values.
2. **Outlier Detection:** Identified numerical outliers using the Interquartile Range (IQR) method.
3. **Categorical Encoding:** Applied One-Hot Encoding to categorical variables.
4. **Feature Correlation:** Analyzed correlations between input features and the target variable.
5. **Feature Selection:** Removed features with an absolute correlation below 0.05, while preserving Age and Days Since Last Purchase.
6. **Feature Scaling:** Applied StandardScaler to standardize input features.
7. **Data Splitting:** Divided the dataset into 80% training data and 20% testing data.

## 6. ANN Architecture

The project uses a multi-layer feedforward Artificial Neural Network.

| Layer | Neurons | Activation |
|---|---:|---|
| Hidden Layer 1 | 74 | ReLU |
| Hidden Layer 2 | 30 | ReLU |
| Hidden Layer 3 | 15 | ReLU |
| Hidden Layer 4 | 10 | ReLU |
| Output Layer | 1 | Sigmoid |

### Model Configuration

- **Optimizer:** Adam
- **Loss Function:** Binary Crossentropy
- **Evaluation Metric:** Accuracy
- **Batch Size:** 100
- **Maximum Epochs:** 100
- **Early Stopping:** Patience of 10 epochs
- **Weight Restoration:** Enabled using `restore_best_weights=True`

## 7. Model Performance

**Testing Accuracy: 84.5%**

The model achieved 84.5% accuracy on the test dataset.

The confusion matrix was used to examine the classification performance of the model.

## 8. Project Workflow

```text
E-Commerce Dataset
        |
        v
Data Cleaning
        |
        v
Missing Value Handling
        |
        v
Outlier Detection (IQR)
        |
        v
Categorical Encoding
        |
        v
Feature Correlation Analysis
        |
        v
Feature Selection
        |
        v
Feature Scaling
        |
        v
Train-Test Split
        |
        v
ANN Model Development
        |
        v
Model Training with Adam
        |
        v
Early Stopping
        |
        v
Model Evaluation
        |
        v
84.5% Testing Accuracy
```

## 9. Model Saving and Reusability

The trained ANN model can be saved in Google Drive using the Keras format.

```python
model.save("ANN_Model.keras")
```

It can later be loaded without retraining:

```python
from tensorflow.keras.models import load_model

model = load_model("ANN_Model.keras")
```

The fitted StandardScaler should also be saved and reused to ensure consistent preprocessing of new data.

## 10. Future Improvements

- Experiment with different ANN architectures and hyperparameters.
- Apply feature importance and explainability techniques.
- Handle class imbalance if present.
- Evaluate using Precision, Recall, F1-score and ROC-AUC.
- Develop an interactive interface for customer churn predictions.
- Deploy the trained model as a web application or API.

## 11. Conclusion

This project demonstrates the application of Artificial Neural Networks in e-commerce customer churn prediction. Through data preprocessing, feature selection, neural network training, and evaluation, the model achieved **84.5% testing accuracy**.

It provides a foundation for understanding customer behavior and developing data-driven customer retention strategies.

---

**Developed using:** Python | TensorFlow | Keras | Scikit-learn

**Project Category:** Deep Learning / Artificial Neural Networks / Customer Churn Prediction
