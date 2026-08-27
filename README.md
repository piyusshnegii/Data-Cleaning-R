# Week 1 – Data Cleaning and Preliminary Analysis with R

## 📌 Project Overview

This project was completed as part of the Week 1 internship task on **Data Cleaning and Preliminary Analysis using R**.

The objective of this project is to demonstrate the process of cleaning, preprocessing, transforming, and performing preliminary exploratory analysis on a publicly available dataset.

For this project, the **Titanic Passenger Dataset** was selected because it contains both numerical and categorical variables along with missing values and potential outliers.

---

## 📊 Dataset

**Dataset:** Titanic Passenger Dataset

The dataset contains information about **891 passengers** and includes variables such as:

- Passenger Class
- Sex
- Age
- Number of Siblings/Spouses
- Number of Parents/Children
- Fare
- Cabin
- Embarkation Port
- Survival Status

**Dataset Source:**

https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv

---

## 🧹 Data Cleaning and Preprocessing

The following data-cleaning techniques were performed using R:

### Missing Values

Missing values were identified using `is.na()` and `colSums()`.

- `Age` missing values were handled using median imputation.
- `Embarked` missing values were handled using mode imputation.
- The `Cabin` variable had a high proportion of missing values, so a `Cabin_Known` indicator was created to preserve information about whether cabin information was available.

### Outlier Detection

Potential outliers were identified using the **Interquartile Range (IQR)** method.

The `Fare` and `Age` variables were examined for extreme values.

Fare values were capped at the 99th percentile rather than removing potentially valid observations.

### Feature Engineering

Additional variables were created, including:

- `FamilySize`
- `IsAlone`
- `Cabin_Known`

### Categorical Encoding

Categorical variables were converted into appropriate numerical/factor representations for analysis.

### Normalization

Numerical variables such as `Age` and `Fare` were standardized using R's `scale()` function.

---

## 📈 Exploratory Data Analysis

The project includes:

- Descriptive statistics
- Missing-value analysis
- Outlier analysis
- Survival analysis
- Correlation analysis
- Distribution analysis
- Data visualizations

### Visualizations

The analysis includes visualizations such as:

- Missing Values Analysis
- Fare Distribution Before and After Capping
- Age Distribution
- Survival Rate by Sex
- Survival Rate by Passenger Class
- Fare Distribution by Passenger Class
- Correlation Heatmap

---

## 🔍 Key Findings

Some important findings from the preliminary analysis include:

- Female passengers had a substantially higher survival rate than male passengers.
- First-class passengers had a higher survival rate compared with second- and third-class passengers.
- The dataset contained significant missing values, particularly in the `Cabin` variable.
- Fare contained several extreme observations that required outlier investigation.
- Passenger class and sex showed strong associations with survival.
- The cleaned dataset contains no remaining missing values after preprocessing.

---

## 🛠️ Tools and Technologies

- **R**
- **RStudio**
- **R Base Functions**
- **ggplot2**
- **dplyr**
- **tidyr**
- **Data Visualization**
- **Statistical Analysis**

---

## 📁 Project Structure

```text
Week1-Data-Cleaning-R/
│
├── analysis.R
├── titanic.csv
├── titanic_cleaned.csv
├── README.md
│
└── figures/
    ├── missing_values.png
    ├── fare_before_after.png
    ├── age_distribution.png
    ├── survival_by_sex.png
    ├── survival_by_class.png
    └── correlation_heatmap.png
