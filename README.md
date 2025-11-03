#  Heart Disease Prediction using Logistic Regression

##  Project Overview
This project applies **Logistic Regression**, a fundamental classification algorithm, to predict the presence of heart disease based on various health and lifestyle indicators. The analysis follows a standard data science pipeline: data loading, preprocessing (using **Label Encoding**), modeling, and evaluation. This serves as a strong portfolio piece demonstrating proficiency in binary classification and model interpretation.

---

##  Dataset
The analysis uses the `heart.csv` dataset, which contains 18 features related to demographics, behavioral habits, and physical health, with the binary target variable being `Heart Disease` (0: No, 1: Yes).

### Sample Data Columns:
* `BMI`, `Smoking`, `Stroke`, `Physical Health`, `Age Category`, `Diabetic`, `Gen Health`, `Sleep Time`.

---

##  Methodology and Code Implementation
The `heart_disease_analysis.py` script executes the following steps:

1.  **Data Preprocessing**: All categorical columns (e.g., `Sex`, `Smoking`, `Age Category`) were converted into numerical values using **`sklearn.preprocessing.LabelEncoder`**.
2.  **Data Split**: The dataset was split into training (80%) and testing (20%) sets.
3.  **Model Training**: A **`Logistic Regression`** classifier was trained on the training data.
4.  **Evaluation**: Model performance was assessed using **Accuracy, a Confusion Matrix, and a Classification Report** on the test data.

---

##  Key Findings and Results
The Logistic Regression model achieved the following performance metrics:

| Metric | Value | Interpretation |
| :--- | :--- | :--- |
| **Overall Accuracy** | **~91.29%** | The model correctly classified the outcome (Heart Disease or No Heart Disease) $91.29\%$ of the time. |
| **Class 0 Recall (No Disease)** | $0.99$ | Excellent at predicting individuals *without* heart disease. |
| **Class 1 Recall (Heart Disease)** | **~0.09** | **Major Weakness:** The model struggles significantly to identify true positive cases (those with heart disease), a consequence of high class imbalance in the original data. |

### Visualization: Confusion Matrix

The confusion matrix plot clearly illustrates the high number of **False Negatives** (Actual Yes, Predicted No), which corresponds directly to the low Class 1 Recall.

---

##  How to Run the Project
To replicate this analysis, follow these steps:

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/](https://github.com/)[YourUsername]/Heart-Disease-Prediction-Logistic-Regression.git
    cd Heart-Disease-Prediction-Logistic-Regression
    ```
2.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
3.  **Execute the Analysis Script:**
    ```bash
    python heart_disease_analysis.py
    ```
    This will run the model, print the classification report, and save the visualization files (`*.png`) to the directory.

### Dependencies (`requirements.txt`)
* `pandas`
* `numpy`
* `scikit-learn`
* `matplotlib`
* `seaborn`

---

##  Next Steps for Improvement
1.  **Addressing Imbalance:** Implement techniques like **SMOTE** (Synthetic Minority Over-sampling Technique) or use the `class_weight` parameter in `Logistic Regression` to improve the poor recall for the Heart Disease class.
2.  **Model Comparison:** Compare the Logistic Regression results with more complex models, such as **Random Forest** or **Gradient Boosting**, to see if performance can be significantly boosted.