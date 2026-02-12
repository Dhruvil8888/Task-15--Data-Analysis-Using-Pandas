# Task 15: Data Analysis Using Pandas

## 📌 Overview
This task focuses on **data analysis using the Pandas library** in Python.  
It demonstrates how to load a dataset, explore its structure, clean missing data, perform filtering and grouping operations, create new calculated columns, and export a cleaned dataset for further use.

This task reflects real-world data analysis workflows used in analytics and machine learning projects.

---

## 🛠 Tools Used
- Python  
- Pandas  
- VS Code / Jupyter Notebook  

---

## 📂 Project Files
- `data_analysis.py` – Data analysis script  
- `data.csv` – Input dataset (sample CSV)  
- `cleaned_data.csv` – Cleaned and processed dataset  

---

## 🔑 Key Concepts Covered
- Loading CSV data into Pandas DataFrame  
- Exploring data using `head()`, `info()`, `describe()`  
- Handling missing values  
- Filtering and sorting data  
- Grouping data and calculating aggregates  
- Creating new calculated columns  
- Exporting cleaned data  
- Interpreting insights from data  

---

## ▶ Setup

Install Pandas (if not already installed):
```bash
pip install pandas
Run the script:

python data_analysis.py
🧾 Source Code (data_analysis.py)
# TASK 15: Data Analysis Using Pandas
# This script demonstrates basic data analysis and cleaning using Pandas

import pandas as pd

# -----------------------------
# 1. Load CSV dataset
# -----------------------------
df = pd.read_csv("data.csv")

# -----------------------------
# 2. Explore dataset
# -----------------------------
print("\n--- First 5 Rows ---")
print(df.head())

print("\n--- Dataset Info ---")
print(df.info())

print("\n--- Statistical Summary ---")
print(df.describe())

# -----------------------------
# 3. Handle missing values
# -----------------------------
# Fill missing numerical values with column mean
df.fillna(df.mean(numeric_only=True), inplace=True)

# -----------------------------
# 4. Filter and sort data
# -----------------------------
# Example: Filter rows where score > 60
filtered_df = df[df["score"] > 60]

# Sort by score descending
filtered_df = filtered_df.sort_values(by="score", ascending=False)

# -----------------------------
# 5. Group data and calculate aggregates
# -----------------------------
# Group by category and calculate average score
grouped_data = df.groupby("category")["score"].mean()
print("\n--- Average Score by Category ---")
print(grouped_data)

# -----------------------------
# 6. Add new calculated column
# -----------------------------
# Example: Add pass/fail column
df["result"] = df["score"].apply(lambda x: "Pass" if x >= 40 else "Fail")

# -----------------------------
# 7. Export cleaned data
# -----------------------------
df.to_csv("cleaned_data.csv", index=False)
print("\nCleaned data exported to cleaned_data.csv")

# -----------------------------
# 8. Insights
# -----------------------------
print("\n--- Insights ---")
print("Total records:", len(df))
print("Average score:", df['score'].mean())
