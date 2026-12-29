# AI Lab 10 – Exploratory Data Analysis (EDA) and Data Preprocessing

## Overview
This practical focuss on Exploratory Data Analysis(EDA) and Data Preprocesing using Python and Pandas,The Iris dataset from Lab 9 is used to explore data quality, understand distributions, and prepare a processed dataset for future machine learning tasks.

## Dataset
- **Name:** Iris Species Dataset
- **Source:** [Kaggle – Iris Dataset](https://www.kaggle.com/datasets/uciml/iris)
- **Records:** 150
- **Columns:** 6

## Tools & Technologies
- Python
- Pandas
- Matplotlib
- Google Colab
- Kaggle

## Practical Tasks
1. Loaded the Iris dataset usinng Pandas.
2. Inspected dataset shape, columns, and data types.
3. Generated descriptive statistics using `df.describe()`.
4. Checked missing values
5. Identified and removed exact duplicate records where present.
6. Created a histogram to visualizes sepal length distributions.
7. Created a separate copy of the original dataset.
8. Handled mising values using mean and mode imputation where required.
9. Encoded the categorical Species column using label encoding.
10. Saved the processed dataset as a CSV file.

## Exploratory Data Analysis
The EDA process included:
- Dataset structure and information
- Numerical descriptive statistics.
- Missing value analysis
- Duplicaterecord analysis.
- Histogram visualization.

## Data Preprocessing
The following preprocesing technique were applied:
- Duplicate removal.
- Missing-value handling.
- Data type inspection.
- Categorical label encoding.

### Target Encoding

| Original Species | Encoded Value |
|---|---:|
| Iris-setosa | 0 |
| Iris-versicolor | 1 |
| Iris-virginica | 2 |

## Files
- `Lab_10_EDA_and_Preprocessing.ipynb` – Completed Google Colab notebook.
- `Iris.csv` – Original dataset.
- `Iris_Cleaned.csv` – Processed dataset.

## Important Note
The original dataset was preserved separately from the processed dataset. No machine learning model was trained in this practical.

## Author
Artificial Intelligence Lab – Lab 10
