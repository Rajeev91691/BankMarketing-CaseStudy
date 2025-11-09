🏦 Bank Marketing Case Study – Frequent Pattern Analysis

This project performs Frequent Pattern Mining on the Bank Marketing Dataset using the Apriori and FP-Growth Algorithms.
The objective is to uncover meaningful relationships between client attributes and marketing outcomes.

📊 Dataset Description

The dataset is taken from the UCI Machine Learning Repository (Bank Marketing Dataset) and contains information about marketing campaigns conducted by a Portuguese banking institution.

Column Name	Description
age	Age of the client
job	Type of job (admin, services, technician, etc.)
marital	Marital status (married, single, divorced)
education	Education level
default	Has credit in default (yes/no)
balance	Average yearly balance in euros
housing	Has housing loan (yes/no)
loan	Has personal loan (yes/no)
contact	Communication type (cellular/telephone)
day	Last contact day of the month
month	Last contact month
duration	Duration of last contact (seconds)
campaign	Number of contacts during this campaign
poutcome	Outcome of the previous campaign
y	Whether the client subscribed to a term deposit (yes/no)

📂 Dataset Link:
Bank Marketing Dataset (CSV)

🎯 Objective

To identify frequent patterns and association rules among bank client attributes that influence whether they subscribe to a term deposit after a marketing campaign.

🧩 Problem Statement

The bank wants to understand which customer attributes, behaviors, or previous outcomes are most associated with successful term deposit subscriptions.
By applying Frequent Pattern Mining, we can discover actionable insights such as:

Which client profiles are most likely to subscribe

What combination of features indicates a higher success rate

How previous campaign outcomes impact current results

⚙️ Methodology
1. Data Preprocessing

Loaded the dataset (bank.csv)

Selected relevant categorical columns

Encoded them into a transaction matrix for mining

2. Frequent Pattern Mining

Applied Apriori Algorithm to extract frequent itemsets

Used minimum support = 0.03 (3%)

Applied FP-Growth Algorithm for comparison

3. Association Rule Generation

Generated rules using metrics: Support, Confidence, and Lift

Filtered high-confidence rules for interpretation

4. Visualization

Frequent itemset bar charts

Support distribution

Confidence vs Lift scatter plot

Bubble plot for top rules

💻 Implementation (Google Colab)

📘 Colab Notebook:
👉 Open in Google Colab
- 📓 [Google Colab Notebook](notebooks/bank_marketing_case_study.ipynb)
Install Dependencies
!pip install mlxtend pandas matplotlib

Run Algorithms
from mlxtend.frequent_patterns import apriori, fpgrowth, association_rules

🧠 Key Results

Frequent Itemsets:
Revealed strong links between job type, housing loan, and subscription response.

High Lift Values:
Found meaningful correlations between “previous success” and “subscription=yes”.

FP-Growth:
Achieved faster execution with similar accuracy compared to Apriori.

📈 Sample Visuals

Support Distribution
(Shows frequency of itemsets in the dataset)
Using Apriori algorithm:
![Frequent Itemsets](images/apriori.png)
Using FP-Growth:
![Frequent Itemsets](images/fpgrowth.png)
Confidence vs Lift Scatter
(Identifies strong association rules visually)
![Confidence vs Lift](images/confidence_vs_lift.png)
🛠️ Technologies Used

Python

Pandas

mlxtend

Matplotlib

Google Colab

👨‍💻 Author

Rajeev Nandan D
B.Tech – Computer Science & Engineering
Registration No: 2023006637
Course: Data Warehousing & Data Mining Project (2025)
Faculty: Dr. Naga Jyothi Pothabathula 