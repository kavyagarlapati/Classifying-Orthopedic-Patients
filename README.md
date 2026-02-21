# Orthopedic Patients Classification

This notebook demonstrates the implementation of supervised machine learning models to classify orthopedic patients based on biomechanical spine measurements.

The focus is on understanding classification techniques, preprocessing structured medical data, performing domain-level analysis, and evaluating model performance using Scikit-learn.

---

## Notebook Overview

The objective of this notebook is to predict the condition of orthopedic patients using measurable spinal attributes derived from radiographic measurements.

The classification task can be structured as:

* **Three-class classification**: Normal, Disk Hernia, Spondylolisthesis
* **Binary classification**: Normal vs Abnormal

The notebook includes:

* Domain analysis of biomechanical parameters
* Data loading and preprocessing
* Exploratory Data Analysis (EDA)
* Feature scaling
* Train-test data splitting
* Implementation of classification algorithms
* Model evaluation and comparison

The purpose is to build a clear understanding of how classification models are applied to real-world medical datasets.

---

## Dataset

The notebook uses an orthopedic patient dataset containing biomechanical features of the spine.

### Features

* Pelvic Incidence (PI)
* Pelvic Tilt (PT)
* Lumbar Lordosis Angle (LLA)
* Sacral Slope (SS)
* Pelvic Radius (PR)
* Degree of Spondylolisthesis (DS)

### Target Variable

Class label indicating:

* Normal
* Disk Hernia
* Spondylolisthesis

The dataset is structured for supervised classification modeling.

---

## Domain Analysis

The biomechanical features represent anatomical measurements used in diagnosing spinal disorders:

* **Pelvic Incidence** describes pelvic alignment
* **Pelvic Tilt** indicates pelvic rotation
* **Lumbar Lordosis Angle** measures lower spine curvature
* **Sacral Slope** defines sacral orientation
* **Pelvic Radius** relates to spinal balance
* **Degree of Spondylolisthesis** measures vertebral slippage

These features collectively help identify abnormal spinal conditions.

---

## Data Preprocessing

The notebook includes:

* Missing value verification
* Statistical summary of the dataset
* Label encoding of class labels
* Feature scaling using `StandardScaler`
* Stratified train-test split
* Consideration of class distribution

---

## Mathematical Foundation

The implemented models follow supervised classification principles where:

* Input features (X) represent biomechanical measurements
* Target variable (y) represents diagnostic class
* The model learns decision boundaries in the feature space to classify patient condition

Classification performance is evaluated using:

* Accuracy
* Precision
* Recall
* Confusion Matrix
* Classification Report

In medical datasets, recall is particularly important to reduce false negatives.

---

## Workflow

Import required libraries
Load dataset
Perform exploratory data analysis
Separate features and target variable
Scale features using StandardScaler
Split data into training and testing sets
Train classification models
Evaluate and compare model performance

---

## Models Implemented

* Logistic Regression
* K-Nearest Neighbors (KNN)
* Decision Tree Classifier

Each model is trained and evaluated to benchmark classification performance.

---

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* KaggleHub (for dataset integration)

---

## Training Credit

This notebook was completed as part of the Machine Learning training conducted by Codinza.

### Learning Outcome

* Gained practical experience with supervised classification algorithms
* Understood preprocessing techniques for structured medical datasets
* Applied feature scaling and stratified train-test splitting
* Compared multiple classification models
* Strengthened foundational knowledge of supervised learning

---

## Author

Kavya Garlapati || Developer || [LinkedIn ↗](https://www.linkedin.com/in/kavya-garlapati/)
