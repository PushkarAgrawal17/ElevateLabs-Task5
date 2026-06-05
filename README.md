# ElevateLabs-Task5
# 🌳 Heart Disease Prediction using Decision Trees and Random Forests

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

---

## 📌 Project Overview

This project explores two powerful tree-based machine learning algorithms:

- 🌳 Decision Tree Classifier
- 🌲 Random Forest Classifier

The goal is to predict the presence of heart disease using patient medical attributes and compare the performance of both models. The project also investigates overfitting, feature importance, and model reliability using cross-validation.

---

## 🎯 Objectives

- Train and visualize a Decision Tree Classifier
- Analyze overfitting by controlling tree depth
- Train a Random Forest Classifier
- Compare model performance
- Interpret feature importance
- Evaluate models using Cross Validation

---

## 🛠️ Tech Stack

| Tool | Purpose |
|--------|---------|
| Python | Programming Language |
| Pandas | Data Manipulation |
| NumPy | Numerical Computing |
| Matplotlib | Visualization |
| Seaborn | Statistical Visualization |
| Scikit-Learn | Machine Learning |

---

## 📂 Dataset

### Heart Disease Dataset

The dataset contains various medical attributes of patients, including:

- Age
- Sex
- Chest Pain Type (cp)
- Resting Blood Pressure (trestbps)
- Cholesterol (chol)
- Maximum Heart Rate (thalach)
- Exercise Induced Angina (exang)
- ST Depression (oldpeak)
- Number of Major Vessels (ca)
- Thalassemia (thal)

### Target Variable

| Value | Meaning |
|---------|---------|
| 0 | No Heart Disease |
| 1 | Heart Disease |

---

## 🔍 Project Workflow

### 1️⃣ Data Loading

The dataset was loaded and inspected for structure and quality.

```python
df = pd.read_csv("data/heart.csv")
```

---

### 2️⃣ Feature Selection

Target Variable:

```python
y = df["target"]
```

Features:

```python
X = df.drop("target", axis=1)
```

---

### 3️⃣ Train-Test Split

The dataset was divided into:

- 80% Training Data
- 20% Testing Data

```python
train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42
)
```

---

## 🌳 Decision Tree Classifier

A Decision Tree model was trained using the training dataset.

```python
DecisionTreeClassifier()
```

### Accuracy

```text
98.54%
```

### Decision Tree Visualization

<p align="center">
  <img src="images/decision_tree.png" width="850">
</p>

### Observation

The Decision Tree learns a hierarchy of decision rules based on patient attributes to classify heart disease cases.

---

## 📉 Overfitting Analysis

Decision Trees can easily overfit when allowed to grow too deep.

To analyze this, multiple trees were trained using different values of:

```text
max_depth
```

### Depth vs Accuracy

<p align="center">
  <img src="images/depth_vs_accuracy.png" width="700">
</p>

### Observation

- Shallow trees underfit the data.
- Very deep trees may memorize training examples.
- An optimal depth balances training and testing performance.

---

## 🌲 Random Forest Classifier

A Random Forest model was trained using 100 decision trees.

```python
RandomForestClassifier(
    n_estimators=100,
    random_state=42
)
```

### Accuracy

```text
98.54%
```

### Why Random Forest?

Random Forest combines multiple decision trees and averages their predictions, reducing overfitting and improving generalization.

---

## 📊 Model Comparison

| Model | Accuracy |
|---------|---------|
| Decision Tree | 98.54% |
| Random Forest | 98.54% |

### Observation

Both models achieved excellent performance on this dataset. Random Forest provides better robustness and generally generalizes better to unseen data.

---

## 🔥 Feature Importance Analysis

Random Forest provides feature importance scores that indicate how influential each feature is during prediction.

### Top Important Features

- Chest Pain Type (`cp`)
- Number of Major Vessels (`ca`)
- Maximum Heart Rate (`thalach`)
- ST Depression (`oldpeak`)
- Thalassemia (`thal`)

### Feature Importance Visualization

<p align="center">
  <img src="images/feature_importance.png" width="700">
</p>

### Interpretation

Chest pain type and the number of major vessels were among the strongest predictors of heart disease in this dataset.

---

## ✅ Cross Validation

Cross Validation was used to evaluate model reliability.

### Results

| Model | Mean CV Score |
|---------|---------|
| Decision Tree | 1.0000 |
| Random Forest | 0.9971 |

### Observation

Both models achieved very high cross-validation scores, indicating consistent predictive performance across multiple data splits.

---

## 📋 Confusion Matrix

```text
[[102   0]
 [  3 100]]
```

### Interpretation

- True Negatives: 102
- True Positives: 100
- False Negatives: 3
- False Positives: 0

The model correctly classified almost all samples with very few errors.

---

## 📁 Project Structure

```text
ElevateLabs-Task5/
│
├── data/
│   └── heart.csv
│
├── images/
│   ├── decision_tree.png
│   ├── depth_vs_accuracy.png
│   └── feature_importance.png
│
├── metrics.csv
│
├── decision_tree_random_forest.ipynb
│
└── README.md
```

---

## 🚀 Getting Started

### Clone Repository

```bash
git clone https://github.com/your-username/ElevateLabs-Task5.git
```

### Navigate to Project

```bash
cd ElevateLabs-Task5
```

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Run Notebook

```bash
jupyter notebook
```

Open:

```text
decision_tree_random_forest.ipynb
```

---

## 📈 Key Findings

- Decision Trees provide interpretable classification rules.
- Tree depth significantly impacts model performance.
- Random Forest reduces overfitting by combining multiple trees.
- Chest pain type and vessel count were highly influential features.
- Both models achieved excellent predictive performance.
- Cross-validation confirmed model consistency.

---

## 🎓 Learning Outcomes

Through this project, I learned:

- Decision Tree Classification
- Random Forest Classification
- Overfitting and Tree Depth Control
- Feature Importance Analysis
- Cross Validation
- Model Comparison Techniques
- Tree-Based Machine Learning Algorithms

---

## 🔮 Future Improvements

- Hyperparameter Tuning
- Grid Search CV
- Gradient Boosting Models
- XGBoost and LightGBM Comparison
- Model Deployment using Flask/FastAPI

---

## 👨‍💻 Author

**Pushkar Agrawal**

B.Tech CSE Student | Machine Learning Enthusiast | AI Learner