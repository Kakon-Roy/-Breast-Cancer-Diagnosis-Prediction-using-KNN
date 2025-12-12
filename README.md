
# Breast Cancer Diagnosis Prediction using KNN & K-Means

This project implements a complete machine learning workflow for diagnosing breast cancer using **K-Nearest Neighbors (KNN)** for classification and **K-Means** for clustering. The dataset includes labeled tumor records classified as *Benign (B)* or *Malignant (M)*.

---

## 📌 Project Workflow

### **1. Load Dataset**
The dataset (`Dataset.csv`) is loaded directly from the working environment. It contains tumor features extracted from breast cancer scans.

### **2. Data Preprocessing**
- **Encoding:**  
  The `diagnosis` column is converted from categorical to numerical:  
  - `M` → `1` (Malignant)  
  - `B` → `0` (Benign)

- **Dropping Unnecessary Columns:**  
  - `id`  
  - `Unnamed: 32`

- **Feature Scaling:**  
  Min-Max Normalization is applied to scale all numeric input variables between 0 and 1 for improved model performance.

---

## 📌 Train/Test Split
The dataset is divided into:
- **80% Training Data**  
- **20% Testing Data**

This ensures reliable and unbiased model evaluation.

---

## 📌 K-Means Clustering (k = 2)
K-Means is used to cluster the dataset into two groups.  
This helps visualize and understand how benign and malignant cases may naturally group based on their features.

---

## 📌 KNN Classification (k = 5)
The main predictive model used is **K-Nearest Neighbors**, trained on the preprocessed dataset.

KNN is chosen because:
- It is simple and interpretable  
- It performs well with normalized feature scales  
- It is suitable for medical dataset classification tasks

---

## 📌 Model Evaluation
The following metrics are used to evaluate performance:
- **Accuracy**
- **Precision**
- **Recall**
- **F1-score**

These give a complete picture of how well the model predicts both classes.

---

## 📊 Example Output Metrics
Typical evaluation results may look like:

```
Accuracy  : ~96%
Precision : ~95%
Recall    : ~95%
F1-score  : ~95%
```

---

## 📁 Project Structure
```
.
├── Dataset.csv
├── Notebook.ipynb
└── README.md
```

---

## 🚀 How to Use (Google Colab)
1. Upload the dataset or use the content-file environment.  
2. Run each notebook cell step-by-step.  
3. Inspect K-Means clusters and KNN performance metrics.  
4. Modify parameters (e.g., number of neighbors) as needed.

---

## 📌 Technologies Used
- Python  
- Pandas  
- NumPy  
- Scikit-Learn  
- Matplotlib  
- Seaborn  

---

## 📜 License
This project is open-source and free for academic and research use.

---

## 🙌 Acknowledgments
Dataset: Wisconsin Breast Cancer Dataset (WBCD)
