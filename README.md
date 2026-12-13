# Task 1: Data Cleaning & Preprocessing

## AI & ML Internship

### Project Overview

This project focuses on cleaning and preprocessing raw data to make it suitable for Machine Learning applications.

The Titanic passenger dataset is used to demonstrate important data preprocessing techniques, including missing value treatment, categorical encoding, feature scaling, and outlier detection.

The objective is to understand how raw data can be transformed into a structured and usable dataset for Machine Learning.

## Objectives

- Load and explore a raw dataset.
- Identify and handle missing values.
- Convert categorical variables into numerical representations.
- Apply normalization and standardization.
- Detect and investigate outliers using visualizations and statistical methods.
- Validate and export processed datasets.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- VS Code / Jupyter Notebook

## Dataset

**Dataset:** Titanic Passenger Dataset

The dataset contains information about Titanic passengers, including age, gender, passenger class, ticket fare, family information, and survival status.

Original dataset: [Titanic Dataset – Data Science Dojo](https://github.com/datasciencedojo/datasets/blob/master/titanic.csv)

## Project Workflow

### 1. Data Loading and Exploration

- Loaded the Titanic dataset using Pandas.
- Examined dataset dimensions and column names.
- Checked data types and statistical summaries.
- Identified missing values and duplicate records.

Initial dataset dimensions: 891 rows × 12 columns.

### 2. Missing Value Treatment

Identified missing values in:

- Age
- Cabin
- Embarked

Applied the following techniques:

- Age: Group-based median imputation using passenger class and gender.
- Cabin: Created a new binary feature named `HasCabin` to preserve cabin availability information, then removed the original Cabin column.
- Embarked: Replaced missing values using mode imputation.

### 3. Categorical Encoding

Converted categorical variables into numerical representations.

- Applied One-Hot Encoding to Sex and Embarked.
- Retained Pclass as an ordinal numerical feature.
- Removed unnecessary text and identifier columns: Name, Ticket, and PassengerId.

### 4. Feature Scaling

Implemented two feature scaling techniques using Scikit-learn.

**Standardization**
- Used StandardScaler.
- Transformed selected numerical features to have approximately zero mean and unit variance.

**Normalization**
- Used MinMaxScaler.
- Transformed selected numerical features into a range of 0 to 1.

### 5. Outlier Detection and Treatment

- Visualized potential outliers using boxplots.
- Applied the Interquartile Range (IQR) method.
- Calculated Q1, Q3, IQR, lower boundaries, and upper boundaries.
- Created a separate IQR-filtered dataset for comparison.

Note: Statistical outliers are not necessarily incorrect observations. The filtered dataset is retained as an exploratory preprocessing output.

### 6. Final Validation

Performed validation checks on the processed datasets:

- Dataset dimensions.
- Missing values.
- Duplicate records.
- Data types.
- Infinite numerical values.

### 7. Dataset Export

Saved the processed datasets as CSV files for further analysis and reuse.

## Repository Structure

```text
Task-1-Data-Cleaning-Preprocessing/
│
├── data/
│   ├── train.csv
│   ├── cleaned_titanic.csv
│   ├── standardized_titanic.csv
│   ├── normalized_titanic.csv
│   ├── titanic_without_outliers.csv
│   └── preprocessing_summary.csv
│
├── notebooks/
│   └── data_cleaning_preprocessing.ipynb
│
├── images/
│   └── outlier_boxplots.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run the Project

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project directory

```bash
cd Task-1-Data-Cleaning-Preprocessing
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the environment

Windows:

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Open the project

```bash
code .
```

Open `notebooks/data_cleaning_preprocessing.ipynb` in VS Code and select the newly created virtual environment as your Jupyter kernel.

Run the notebook cells in order.

Note: The notebook uses relative paths. Run it with the project directory and expected folder structure intact.

## Key Learnings

Through this project, I gained practical experience in:

- Exploratory Data Analysis.
- Handling missing data.
- Categorical variable encoding.
- Feature normalization and standardization.
- Statistical outlier detection.
- Data validation.
- Preparing structured datasets for Machine Learning.

## Conclusion

This project demonstrates an end-to-end data cleaning and preprocessing workflow using Python.

It helped develop practical knowledge of transforming raw data into structured datasets and understanding the importance of data quality in Machine Learning.

---

**Internship:** AI & ML Internship

**Task:** Task 1 – Data Cleaning & Preprocessing

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn