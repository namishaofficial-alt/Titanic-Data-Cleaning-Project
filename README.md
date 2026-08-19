# Titanic-Data-Cleaning-Project
Titanic Survival Prediction - Data Cleaning Project using Python, Pandas and Scikit-learn.
# Titanic Survival Prediction – Data Cleaning Project

## 📌 Project Overview

This project focuses on cleaning and preprocessing the Titanic dataset using Python and Pandas. The project demonstrates basic data analysis, missing data handling, categorical variable encoding, and visualization.

## 🎯 Objectives

* Load the Titanic dataset using Pandas.
* Analyze the dataset using `.info()` and `.describe()`.
* Identify and handle missing values.
* Perform mean/median imputation.
* Encode categorical variables using LabelEncoder and OneHotEncoder.
* Visualize the age distribution using Matplotlib and Seaborn.
* Export the cleaned dataset as a CSV file.

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Google Colab
* GitHub

## 📂 Files Included

| File                          | Description                       |
| ----------------------------- | --------------------------------- |
| `Titanic_Data_Cleaning.ipynb` | Complete Python code and analysis |
| `titanic.csv`                 | Original Titanic dataset          |
| `cleaned_titanic.csv`         | Cleaned and encoded dataset       |
| `age_distribution.png`        | Age distribution visualization    |

## 🔧 Data Cleaning

The following techniques were used:

* Age missing values → Median imputation
* Fare missing values → Median imputation
* Embarked missing values → Mode imputation
* Cabin column → Removed because of a large number of missing values

## 🔤 Encoding

### Label Encoding

The `Sex` column was encoded using `LabelEncoder`.

### One-Hot Encoding

The `Embarked` column was encoded using `OneHotEncoder`.

## 📊 Visualization

An age distribution histogram was created using Seaborn and Matplotlib.

## ✅ Result

The Titanic dataset was successfully cleaned, categorical variables were encoded, the age distribution was visualized, and the final cleaned dataset was exported as `cleaned_titanic.csv`.

## 👩‍💻 Author

Namisha Admane
