# Titanic Survival Prediction Analysis

## Project Overview
The Project entailed analysis of the Titanic Dataset to understand the Passengers Survival rates and the features that influenced the survival and build machine learning models capable of predicting survival outcomes.
The analysis focuses on understanding the factors that influenced survival during the Titanic disaster using data analysis, visualization, preprocessing, and predictive modeling techniques.

The project demonstrates the complete data analysis workflow including:
- Data cleaning
- Exploratory Data Analysis (EDA)
- Feature engineering
- Data preprocessing
- Model training
- Model evaluation
- Visualization of findings

# Problem Statement
The goal of this project is to predict whether a passenger survived the Titanic disaster based on features such as:
- Age
- Gender
- Passenger class
- Fare
- Family size
- Embarkation port
This is a supervised machine learning classification problem.

# Dataset Source and Information
The dataset used is the Titanic dataset from Kaggle, https://www.kaggle.com/datasets/yasserh/titanic-dataset

Main features include:

| Column | Description |
|---|---|
| PassengerId | Unique passenger identifier |
| Survived | Survival status (0 = No, 1 = Yes) |
| Pclass | Ticket class |
| Name | Passenger name |
| Sex | Gender |
| Age | Passenger age |
| SibSp | Number of siblings/spouses aboard |
| Parch | Number of parents/children aboard |
| Ticket | Ticket number |
| Fare | Ticket fare |
| Cabin | Cabin number |
| Embarked | Port of embarkation |

# Objectives
The objectives of this project are to:
- Understand the Titanic dataset
- Identify patterns affecting survival
- Clean and preprocess the data
- Visualize important trends
- Train machine learning classification models
- Evaluate model performance
- Compare model results

## Programming Language
- Python

## Libraries
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Tools & Environment
- JupyterNotebook
- VS Code
- Git & GitHub

# Project Workflow

## 1. Data Loading
The dataset was imported using Pandas and explored to understand its structure and contents.

## 2. Data Cleaning
Several preprocessing steps were performed including:
Data cleaning and Explonatroy Data Analysis (EDA)
- Dropped the cabin column since it contained 70 percent missing
- Age and Embarked - we filled the missing data using the median and the most frequent respectively.
- Encoded the sex and embarked using OneHot-Encoding .
- Dropped PassangerID, Ticket, Name - because they are string and wont have an impact on our model training.
- Data Modeling and regression - used Linear Regression and Random Forest.

## 3. Exploratory Data Analysis (EDA)
Visualizations and statistical analysis were conducted to identify relationships between variables and survival outcomes.

Examples of analysis performed:
- Survival by age boxplot
- Survival count per class
- Age distribution
- Correlation analysis

## 4. Feature Engineering
No new features were created hence used the available features

## 5. Data Splitting
The dataset was split into:
- Training set
- Testing set

## 6. Model Building
Different classification algorithms were trained and tested including:
- Logistic Regression
- GradientBoostingClassifier
- Random Forest
- K-Nearest Neighbors

## 7. Model Evaluation
Models were evaluated using:
- Accuracy score
- Confusion matrix
- Classification report
- Cross-validation

# Data Visualization

The project includes several visualizations such as:
- Boxplots
- Histograms
- Heatmaps
- Bar charts
- Survival comparison plots

These visualizations help in understanding passenger characteristics and survival trends.

# Key Insights
Some important findings from the analysis include:

- Female passengers had a significantly higher survival rate than males.
- First-class passengers were more likely to survive.
- Younger passengers had slightly better survival chances.
- Higher ticket fares were associated with increased survival probability.
- Passenger ticket Class was positively correlated to the fare amount.

# Challenges Faced
Some challenges encountered during the project included:
- Missing values in Age and Cabin columns
- Handling categorical variables
- Avoiding overfitting
- Feature selection

# Future Improvements
Possible improvements for the project:
- Hyperparameter tuning
- Ensemble learning
- Advanced feature engineering
- Cross-validation optimization
- Deployment using Streamlit or Flask


# Conclusion
This project successfully demonstrates the end-to-end machine learning workflow using the Titanic dataset. Through data preprocessing, visualization, and model evaluation, valuable insights were obtained regarding factors affecting passenger survival.

The project also highlights the importance of data cleaning, feature engineering, and proper model evaluation in predictive analytics.
