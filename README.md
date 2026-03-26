# Titanic Data Preprocessing Project

## Project Overview
This project demonstrates basic data preprocessing techniques applied to the classic Titanic dataset. The preprocessing steps include handling missing values and encoding categorical variables, which are essential skills for any data science workflow.

## Dataset
The dataset used is the Titanic passenger list from Kaggle, containing information about passengers including:
- Age (with missing values)
- Sex (categorical variable)
- Other passenger details and survival outcomes

**Source**: [Titanic Dataset on GitHub](https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv)

## Preprocessing Steps

### 1. Handling Missing Values
- **Age Column**: Missing age values are imputed using the median age of all passengers
- Method used: `SimpleImputer` with median strategy from scikit-learn

### 2. Encoding Categorical Variables
- **Sex Column**: Converted from categorical (male/female) to numerical format
- Method used: `LabelEncoder` from scikit-learn
- Mapping: Female → 0, Male → 1

## Requirements
```bash
pip install pandas scikit-learn
