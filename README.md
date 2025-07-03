# 📄 README — Malware Classification Project

## 🔎 Overview

This project addresses the problem of **binary malware classification** using static analysis of Portable Executable files. The goal is to automatically classify files as either **malicious (1)** or **benign (0)**, based on a set of engineered features extracted without dynamic execution.

We focused on robust preprocessing (handling missing values and outliers), effective feature engineering, and systematic model selection to achieve high predictive accuracy while maintaining generalization.

---

## 📂 Order of Reading

### 1️⃣ **Project Instructions**

Start by reading the files in the **Project Instructions** folder 

* `Final Project - Introduction to Machine Learning 2023.pdf`
* `Final Project - Feature Information.pdf`

These documents provide the official problem description, dataset details, and initial feature explanations.

---

### 2️⃣ **Jupyter Notebook (`notebook_22.ipynb`)**

Next, open the main Jupyter notebook. This file contains the **full implementation**, including data loading, cleaning, feature analysis, model training, and evaluation. It shows every practical step taken to develop the final classifier.

---

### 3️⃣ **Written Report (`Report_22.docx`)**

Read the written report **side by side** with the notebook.
The report complements the code by providing:

* Motivation behind each preprocessing and modeling decision
* Theoretical and technical justifications
* Detailed insights into challenges and design choices

---

## ✅ Grade is 83 

Although I would have preferred a higher score, most of the deductions were related to the original report. I’ve now significantly refined and corrected it.
(i could not find the orignal grading file , i only have the final grade)

---

## ✅ Key Highlights

* **Thorough static analysis:** Focused exclusively on static PE file features (no dynamic execution), enabling safe and fast malware prediction.
* **Advanced preprocessing:** Custom imputation strategies, certainty-weighted feature engineering for file types, and robust two-stage outlier mitigation.
* **Feature reduction:** Combined backward feature selection and exploratory PCA to reduce dimensionality while preserving predictive power.
* **Comprehensive model benchmarking:** Evaluated Logistic Regression, KNN, Decision Tree, and Random Forest with systematic grid search hyperparameter optimization.
* **Strong evaluation framework:** Used confusion matrices, ROC curves, and K-Fold cross-validation to ensure model validity and guard against overfitting.
* **Explainability emphasis:** Detailed feature importance analysis and engineered interpretability features (e.g., `file_type_malware_proba`) to support practical deployment.

