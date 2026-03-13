# Credit Score Classification

This project focuses on building a machine learning model to classify
customer credit scores based on financial and behavioral attributes. The
objective is to analyze customer data, perform preprocessing and
exploratory data analysis, and train models that can accurately predict
a customer's credit score category.

## Project Overview

Financial institutions often evaluate customer creditworthiness before
approving loans or credit cards. This project uses machine learning
techniques to classify customers into different credit score categories
based on their financial history and profile.

The notebook demonstrates the complete data science workflow including:

-   Data loading
-   Data cleaning and preprocessing
-   Exploratory Data Analysis (EDA)
-   Feature engineering
-   Model training
-   Model evaluation

## Dataset

The dataset contains customer financial information such as:

-   Age
-   Occupation
-   Annual Income
-   Monthly In-hand Salary
-   Number of Bank Accounts
-   Number of Credit Cards
-   Interest Rate
-   Number of Loans
-   Delay from Due Date
-   Credit Mix
-   Outstanding Debt
-   Credit Utilization Ratio
-   Payment Behaviour

The target variable represents the Credit Score category of a customer.

## Project Workflow

### 1. Importing Libraries

Essential Python libraries are imported for data manipulation,
visualization, and machine learning.

Examples include: - pandas - numpy - matplotlib - seaborn - scikit-learn

### 2. Data Loading

The dataset is loaded into a pandas DataFrame for analysis.

### 3. Exploratory Data Analysis (EDA)

EDA is performed to understand the structure and patterns in the data.

Key steps include: - Checking missing values - Understanding feature
distributions - Visualizing relationships between variables -
Identifying outliers

### 4. Data Cleaning and Preprocessing

-   Dropping unnecessary columns
-   Fixing incorrect data types
-   Handling missing values
-   Correcting inconsistent categorical values

### 5. Feature Engineering

-   Encoding categorical variables
-   Normalizing numerical features
-   Removing redundant or highly correlated features

### 6. Model Training

Machine learning models are trained using the cleaned dataset to predict
the credit score class.

Algorithms that can be used: - Logistic Regression - Decision Tree -
Random Forest - Gradient Boosting

### 7. Model Evaluation

Model performance is evaluated using:

-   Accuracy
-   Confusion Matrix
-   Precision
-   Recall
-   F1 Score

## Technologies Used

-   Python
-   Jupyter Notebook
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Scikit-learn

## How to Run the Project

1.  Clone the repository

git clone
https://github.com/your-username/credit-score-classification.git

2.  Navigate to the project directory

cd credit-score-classification

3.  Install dependencies

pip install -r requirements.txt

4.  Run the notebook

jupyter notebook

## Project Structure

Credit-Score-Classification/

├── Credit Score Classification.ipynb\
├── dataset.csv\
├── README.md\
└── requirements.txt

## Future Improvements

-   Hyperparameter tuning
-   Cross-validation
-   Model deployment using Flask or FastAPI
-   Building a credit score prediction web application

## Conclusion

This project demonstrates how machine learning can be applied to
financial datasets to classify customer credit scores and assist
financial institutions in making better lending decisions.
