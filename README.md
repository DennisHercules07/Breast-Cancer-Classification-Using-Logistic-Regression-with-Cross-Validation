Perfect — below is a clean, well-structured README you can **copy and paste directly** into your `README.md`.

---

#  Breast Cancer Classification Using Logistic Regression

##  Overview

This project implements a **Logistic Regression** classifier to predict whether a breast tumor is **malignant** or **benign** using the Breast Cancer Wisconsin dataset from Scikit-Learn.

The project covers the complete machine learning workflow:

* Exploratory Data Analysis (EDA)
* Feature correlation analysis
* Model training and evaluation
* Cross-validation

---

##  Dataset

The dataset consists of features computed from digitized images of fine needle aspirate (FNA) of breast masses. These features describe characteristics of the cell nuclei present in the image.

Examples of features include:

* Mean radius
* Mean texture
* Mean perimeter
* Mean area
* Mean smoothness
* Worst area
* Worst symmetry

Target labels:

* `0` → Malignant
* `1` → Benign

This is a **binary classification problem**.

---

##  Exploratory Data Analysis

The following analysis steps were performed:

* Displayed dataset structure and feature names
* Inspected the first 5 rows
* Plotted histograms of selected features:

  * Worst symmetry
  * Mean texture
  * Worst area
* Computed feature correlation matrix
* Visualized relationships using Seaborn pairplots

### Key Observations

* Strong positive correlation between:

  * Mean radius and mean perimeter
  * Mean radius and mean area
* Weak correlation between mean texture and other features
* Features such as **mean radius**, **mean perimeter**, and **mean area** show good class separation
* **Worst area** appears to be the most indicative feature for distinguishing between malignant and benign tumors

---

##  Model Implementation

Algorithm used:
**Logistic Regression (max_iter=5000)**

### Steps:

1. Split dataset into:

   * 70% Training set
   * 30% Test set
2. Trained Logistic Regression model
3. Evaluated performance on both training and test data
4. Applied 5-Fold Cross-Validation for robust performance estimation

---

##  Model Performance

* Accuracy on full dataset: ~95.78%
* Training accuracy: ~95.73%
* Test accuracy: ~94.15%
* 5-Fold Cross-Validation average accuracy: ~95%

The model performs very well, with only a small drop from training to test accuracy, indicating good generalization and minimal overfitting.

---

##  Evaluation Metric

For classification models, `.score()` returns **accuracy**, defined as:

Accuracy = (TP + TN) / (TP + TN + FP + FN)

Where:

* TP = True Positives
* TN = True Negatives
* FP = False Positives
* FN = False Negatives

Accuracy represents the proportion of correctly classified samples.

---

##  Why Cross-Validation?

Cross-validation was used to:

* Prevent overfitting
* Provide a more reliable estimate of model performance
* Improve generalization
* Reduce evaluation bias

5-Fold Cross-Validation ensures the model performs consistently across different subsets of the data.

---

##  Technologies Used

* Python
* NumPy
* Seaborn
* Matplotlib
* Scikit-Learn

---

##  Skills Demonstrated

* Data exploration and visualization
* Correlation analysis
* Binary classification
* Model evaluation
* Cross-validation
* End-to-end machine learning workflow

---

##  How to Run

1. Clone the repository
2. Install required packages:

   ```
   pip install -r requirements.txt
   ```
3. Open the notebook:

   ```
   jupyter notebook breast-cancer-logistic-regression.ipynb
   ```

---

##  Conclusion

This project demonstrates how Logistic Regression can effectively classify breast cancer tumors with high accuracy. It highlights the importance of feature analysis, proper dataset splitting, and cross-validation in building reliable machine learning models.

---


