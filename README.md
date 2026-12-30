Amazon Prime Churn Prediction (Power BI & Data Cleaning)

Power BI Dashboard

The cleaned dataset is designed to be loaded directly into Power BI Desktop for interactive churn analysis and executive reporting.

<img width="1344" height="750" alt="image" src="https://github.com/user-attachments/assets/5535d0b3-db8c-4d7f-8ba7-261d5b448660" />

Project Overview

This project focuses on cleaning, preprocessing, and exploring a messy customer dataset for an Amazon Prime Churn Prediction task. Using Python pandas, matplotlib, seaborn, and interactive power BI dashboard, the notebook identifies and resolves common real-world data quality issues—such as missing values, duplicate entries, inconsistent formatting, and unrealistic outliers—before exporting a clean, analysis-ready dataset.

Churn: It means a customer stopping their subscription or ending their relationship with a service over a given period.

1 (Churned): The customer canceled or did not renew their subscription.

0 (Retained / Active): The customer stayed subscribed.

Dataset Summary

Raw File: messy_amazon_prime_churn_teaching.csv

Initial Shape: 515 rows × 15 columns

Cleaned File: cleaned_amazon_prime_churn_data.csv

Final Shape: 500 rows × 15 columns

Data Cleaning Workflow

Data Visualizations & Missing Value Visualization

Loaded the dataset and checked dimensions (df.shape), data types (df.info()), and null counts.
Plotted a bar chart of columns containing missing values before cleaning:

<img width="1700" height="966" alt="image" src="https://github.com/user-attachments/assets/180e8dce-5f97-44d8-9496-29b367201425" />


2.Duplicate Removal

Identified and dropped 15 duplicate rows, resetting the DataFrame index to yield 500 unique customer records.

3.Data Type & String Formatting Fixes

monthly_fee: Stripped the $ symbol and whitespace, then converted values to numeric (float64) using pd.to_numeric(..., errors='coerce').
tenure_months: Stripped the 'months' suffix and whitespace, then converted values to numeric (int64).

4.Categorical Standardization

Normalized inconsistent casing and extra whitespace in device_type and plan_type using .str.strip().str.lower().map(...):
device_type  Mobile, TV, Desktop, Tablet
plan_type  Monthly, Annual

5.Handling Missing Values (Imputation)

Numerical columns (age, monthly_fee, days_since_last_login, avg_rating): Imputed using the median of each column.
Categorical column (region): Imputed using the mode (most frequent value).
Re-verified with a missing-value check to confirm zero remaining nulls.

6.Outlier Capping (Clipping)

Clipped age to a realistic range of [15,90] to fix negative or extreme values.
Clipped watch_hours_per_week to a valid range of [0,70].

7.Exploratory Data Analysis (EDA)

Generated a Seaborn scatter plot comparing monthly_fee vs. watch_hours_per_week to inspect customer engagement across different fee levels.

8.Export

Saved the cleaned DataFrame to cleaned_amazon_prime_churn_data.csv (index=False).

9. Scatter Plot: 
Plotted a scatter plot using Seaborn comparing monthly_fee and watch_hours_per_week (alpha=0.6) to inspect engagement patterns and spot outliers.

<img width="1138" height="910" alt="image" src="https://github.com/user-attachments/assets/03f79e15-8388-4fad-bc79-8c18da1762a6" />

	
Git Commands:

Finally, Used git commands in terminal to push the project into the GITHUB

1.Create Repo: Creating the repository from the github portal

2.Cloning : Cloning the repo to our local machine

Command:
    
    Git clone “URL of the Repo”
3.New branch: Creating a new branch after cloning the repo and then drag and drop the modified files/folders into the repo folder in your local machine and then create a branch

Command:
    
    Git checkout -b <new_branch_name>
    
4.Checking Status: Checking the branch status to which branch it is connected.

Command:

    Git status

5.Adding the files changed: Add the modified files to the git

Command:

    Git add <File_name or Folder_name>

6.Commit the files: Commit the files to the github repo

Command:

    Git commit -m “Message”

Push: Pushing the file to the new branch

Command:

    Git push –-set-upstream origin <branch_name>

8.Pull Request: Compare and raise a pull request to merge the code into the branch from github portal




