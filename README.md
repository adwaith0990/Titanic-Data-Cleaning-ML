# 🚢 Titanic Data Cleaning & Machine Learning

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-purple)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange)
![Status](https://img.shields.io/badge/Project-Completed-success)

## 📌 Project Overview

This project focuses on cleaning, analyzing, and preparing the Titanic passenger dataset for Machine Learning.

The main objective is to identify missing values, duplicate records, incorrect data types, and inconsistent values, followed by data preprocessing, exploratory data analysis (EDA), outlier treatment, and predictive modeling.

Two Machine Learning algorithms are implemented to predict whether a passenger survived the Titanic disaster.

## 🎯 Project Objectives

- Identify and handle missing values.
- Detect duplicate records.
- Identify inconsistent values.
- Correct incorrect data types.
- Perform Exploratory Data Analysis (EDA).
- Detect and handle outliers.
- Encode categorical variables.
- Perform feature selection.
- Apply feature scaling.
- Train and evaluate Machine Learning models.

## 🛠️ Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Statistical analysis and Z-score |
| Scikit-learn | Machine Learning |
| Jupyter Notebook | Development environment |

## 📊 Project Workflow

### 1. Data Collection
- Load the Titanic dataset using Pandas.
- Understand the dataset structure.

### 2. Data Cleaning
- Identify missing values.
- Handle missing values using median and mode.
- Detect duplicate records.
- Handle inconsistent values.
- Correct data types.

### 3. Exploratory Data Analysis (EDA)
- Survival distribution.
- Survival by gender.
- Passenger class and fare analysis.
- Age distribution and survival.
- Correlation heatmap.

### 4. Outlier Detection & Treatment
- Histogram analysis.
- Boxplot visualization.
- Z-score method.
- Interquartile Range (IQR).
- Fare outlier capping.

### 5. Data Preprocessing
- Label encoding.
- One-hot encoding.
- Feature selection.
- Train-test splitting.
- Standardization using StandardScaler.

### 6. Machine Learning Models

Two classification algorithms are implemented:

**Logistic Regression**
- Used for binary classification.
- Predicts passenger survival.

**Random Forest Classifier**
- Uses multiple decision trees.
- Helps identify important prediction features.

### 7. Model Evaluation

Models are evaluated using:

- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1-Score
- Classification Report

## 📁 Project Structure

```text
Titanic-Data-Cleaning-ML/
│
├── titanic_ml_complete.ipynb
├── titanic.csv
├── titanic_cleaned_ml.csv
├── README.md
└── requirements.txt
```

## ⚙️ Installation & Execution

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to Project Folder

```bash
cd Titanic-Data-Cleaning-ML
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Project

Open:

`titanic_ml_complete.ipynb`

Run all cells to perform data cleaning, visualization, preprocessing, and Machine Learning model evaluation.

## 📈 Expected Outputs

- Cleaned Titanic dataset.
- Missing-value analysis.
- Data visualization charts.
- Outlier detection and treatment.
- Machine Learning predictions.
- Model evaluation reports.
- Random Forest feature importance.

## 📂 Dataset

The project uses the Titanic passenger dataset containing information such as:

- Passenger ID
- Passenger Class
- Name
- Sex
- Age
- Number of Siblings/Spouses
- Number of Parents/Children
- Ticket
- Fare
- Cabin
- Embarked
- Survival Status

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Data cleaning and preprocessing.
- Handling missing and duplicate values.
- Exploratory Data Analysis.
- Statistical outlier detection.
- Feature engineering and encoding.
- Machine Learning model development.
- Model evaluation and interpretation.

## 👨‍💻 Author

**Data Science & Machine Learning Project**

Developed using Python, Pandas, and Scikit-learn.

## 📜 License

This project is intended for educational and learning purposes.
