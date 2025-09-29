Exploratory Data Analysis of Titanic Survival

Project Overview

This project performs an in-depth exploratory data analysis (EDA) on the classic Titanic dataset. The goal is to uncover patterns and insights into the factors that influenced passenger survival during the tragic sinking of the Titanic. The analysis involves data cleaning, statistical inspection, and creating various visualizations to understand the relationships between different passenger attributes and their survival outcome.

This project was completed as part of an internship task (Task 5).

---

📊 Dataset

The dataset used for this analysis is the "Titanic - Machine Learning from Disaster" dataset, which is publicly available on Kaggle. It contains demographic and travel information for 891 passengers of the Titanic.

- Source: [Kaggle: Titanic - Machine Learning from Disaster](https://www.kaggle.com/c/titanic)

---

🛠️ Tools and Libraries Used

- Python: The core programming language for the analysis.
- Pandas: Used for data manipulation, cleaning, and inspection.
- Matplotlib & Seaborn: Used for creating a wide range of static, animated, and interactive visualizations.
- Jupyter Notebook (in VS Code): Used as the interactive environment for writing and executing code.

---

📈 Analysis and Key Findings

The analysis focused on understanding the dataset's structure and the relationships between variables. The key steps included:

1.  Data Loading and Inspection: Initial review of the data's structure, types, and missing values.
2.  Data Cleaning: Handled missing values in the `Age` and `Embarked` columns to prepare the data for analysis.
3.  Univariate Analysis: Explored individual variables like survival count, passenger class distribution, and age distribution.
4.  Bivariate Analysis: Investigated the relationship between different variables (e.g., survival by gender, survival by class).

Key Insights:

Survival Rate: A significant majority of the passengers (around 61%) did not survive the disaster.
Gender Impact: Gender was a critical factor in survival. Females had a much higher survival rate (over 70%) compared to males (under 20%), reflecting the "women and children first" protocol.
Socio-Economic Status: Passenger class was a strong predictor of survival. First-class passengers had a survival rate of over 60%, while third-class passengers had the lowest rate at approximately 24%.
Age Distribution: The majority of passengers were young adults between the ages of 20 and 40. First-class passengers were, on average, older than those in other classes.

---

🚀 How to Run this Project

To replicate this analysis, please follow these steps:

1.  Clone the repository:
    ```bash
    git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
    ```
2.  Navigate to the project directory:
    ```bash
    cd your-repo-name
    ```
3.  Install the required libraries:
    ```bash
    pip install pandas matplotlib seaborn jupyterlab
    ```
4.  Open the Jupyter Notebook:
    Open the `titanic_analysis.ipynb` file in VS Code or Jupyter Lab to view and run the analysis.

---

