# 🧬 Cancer Prediction using Machine Learning

This project aims to build a **Cancer Prediction Model** using machine learning techniques to classify whether a patient is likely to have cancer based on diagnostic data. The implementation is done in Python using **pandas**, **scikit-learn**, and related libraries.

---

## 📘 Overview

Early detection of cancer can significantly improve treatment outcomes. This project uses a supervised learning approach to predict cancer presence using patient data.  
The dataset is preprocessed, analyzed, and passed into a **Logistic Regression** model to predict the diagnosis results.

---

## 🗂️ Dataset Description

The dataset used in this project typically contains diagnostic measurements of cell nuclei obtained from breast cancer biopsies.  
Each record includes numerical features computed from digitized images of the cell nuclei.

**Common attributes include:**
- Mean radius, texture, perimeter, area, smoothness, compactness, etc.  
- Diagnosis label:  
  - `M` → Malignant (Cancerous)  
  - `B` → Benign (Non-cancerous)

You can use the **Breast Cancer Wisconsin (Diagnostic) Dataset** available from the `sklearn.datasets` library or a CSV file version of the same.

---

## ⚙️ Technologies and Libraries Used

- **Python 3.x**
- **pandas** – for data handling and preprocessing  
- **scikit-learn** – for model building and evaluation  
- **NumPy** – for numerical operations  
- **Matplotlib / Seaborn** – for visualization  

---

## 🧩 Workflow

1. **Importing Libraries**  
   All required machine learning and data handling libraries are imported.

2. **Loading Dataset**  
   The dataset is read using `pandas` and inspected for structure and missing values.

3. **Data Preprocessing**  
   - Cleaning data (handling missing values, encoding labels).  
   - Splitting the dataset into features (X) and target (y).  
   - Dividing data into **training** and **testing** sets using `train_test_split`.

4. **Model Training**  
   A **Logistic Regression** model from `sklearn.linear_model` is trained on the dataset.

5. **Model Evaluation**  
   The model is evaluated using:
   - **Accuracy Score**
   - **Confusion Matrix**
   - **Classification Report**

6. **Result Interpretation**  
   The evaluation metrics are used to analyze the performance and accuracy of the prediction model.

---

## 📊 Output

The notebook displays:
- **Accuracy Score** of the Logistic Regression model  
- **Confusion Matrix** showing correct and incorrect predictions  
- **Classification Report** including **precision**, **recall**, and **F1-score**  
