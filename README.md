# 🧠 K-Nearest Neighbors (KNN) Classification
---
<img width="1024" height="936" alt="Thumnail3" src="https://github.com/user-attachments/assets/2dc51fe6-4063-47d4-97d7-14e96151ea85" />

---
## 📌 Project Overview

This project implements the **K-Nearest Neighbors (KNN)** algorithm for classification using the **Iris dataset**.
The main objective was to understand instance-based learning, explore the role of distance metrics, tune the value of **K**, and evaluate model performance using multiple metrics.

By the end of this task, I was able to:

  - Train and test a **KNN** classifier with normalized features.

  - Experiment with different values of **K**.

  - Evaluate using **accuracy, confusion matrix**, and **classification report**.

  - Visualize **decision boundaries** to understand how KNN classifies new instances.

---
## ⚙️ Tech Stack

  - **Language**: Python

  - **Libraries**: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

---
## 📂 Dataset

  - **Name:** Iris.csv

  - **Source:** Included in the repository (already available in the Jupyter folder).

  - **Shape:** 150 rows × 5 columns (4 features + 1 target).

```
import pandas as pd
data = pd.read_csv("Iris.csv")
print("Shape:", data.shape)
data.head()
```

---
## 🔄 Workflow

  **1. Data Preprocessing**

Loaded dataset (Iris.csv).

Checked missing values and dataset shape.

Normalized features using StandardScaler.

  **2. Train/Test Split**

Split the dataset into training and testing sets (70% train, 30% test).

  **3. Model Training**

Trained KNeighborsClassifier with different values of K.

Chosen optimal K based on test performance.

  **4. Model Evaluation**

  - **Accuracy score:** ~96%

Confusion matrix and classification report were generated.

**📊 Confusion Matrix**
<img width="1531" height="800" alt="knn_confusion_matrix" src="https://github.com/user-attachments/assets/66a0ad81-aff3-40be-a72d-d771742f86d7" />


 **📈 Accuracy vs K Plot**
<img width="2590" height="834" alt="knn_k_vs_accuracy" src="https://github.com/user-attachments/assets/5cd3d7a5-a708-420b-bdc1-57081a576acc" />


  **5. Decision Boundary Visualization**

Visualized how KNN separates classes in a 2D feature space.

**🖼️ Decision Boundary**
<img width="2532" height="934" alt="knn_decision_boundary" src="https://github.com/user-attachments/assets/409f8899-0108-411c-ae6a-0b5721bdcbbc" />

---
## 📊 Results

  - **Best K:** 5

  - **Accuracy:** ~96%

  - **Confusion Matrix** shows minimal misclassifications.

  - **Decision Boundary** visualization confirms clear separation of Iris species.

  - **Source:** Included in the repository (already available in the Jupyter folder).

  - **Shape:** 150 rows × 5 columns (4 features + 1 target).

----
## 📚 Acknowledgments

These resources greatly helped me understand both the **theoretical foundations** of K-Nearest Neighbors (KNN) and its **practical implementation in Python**. They provided insights into distance metrics, normalization, model evaluation, and decision boundary visualization.

**References Consulted:**

  - A comparative analysis of K-Nearest Neighbor, Genetic, Support Vector Machine, Decision Tree, and Long Short Term Memory algorithms in machine learning – Malti Bansal, Apoorva Goyal, Apoorva Choudhary.

  - STAT479: Machine Learning Lecture Notes – Sebastian Raschka, University of Wisconsin Madison.

  - Rich Zemel, Raquel Urtasun and Sanja Fidler, University of Toronto.

  - K-Nearest Neighbour – Tushar B. Kute.

  - Application of the K-Nearest Neighbor Machine Learning Algorithm to Predict Sales of Best-Selling Products – Muhtajuddin Danny, Asep Muhidin, Akhiratul Jamal.

  - Introduction to machine learning: k-nearest neighbors – Zhongheng Zhang.

  - Instance Based Learning: K-Nearest Neighbor (KNN) Algorithm – Rohini College of Engineering and Technology.

  - Applied Machine Learning: K-Nearest Neighbor – Derek Hoiem.

  - KNN: K-Nearest Neighbours, CS456 Machine Learning Spring 2023 – Rahul Vishwakarma, Jyothish Kumar J.

✅ With this project, I successfully demonstrated **KNN classification** on the Iris dataset, explained the role of K, and visualized the model’s decision-making process.

___
## 📝 Author
**Arao Macaia**

AI & ML Internship Task 6 (2025)
