# restaurant-branch-performance-EDA
Exploratory data analysis of restaurant branches to uncover patterns in revenue, profit, customers, marketing spend, staff count, delivery time, ratings, regions, and store types using statistics, visualizations, and correlation analysis.

# 🍽️ Restaurant Branch Performance — Exploratory Data Analysis

## 📌 Project Overview

This project performs a complete **Exploratory Data Analysis (EDA)** on a Restaurant Branch Performance Dataset using **Python, Pandas, NumPy, Matplotlib, and Seaborn**.

The analysis focuses on understanding restaurant performance and identifying meaningful patterns and relationships between factors such as **customers, revenue, profit, marketing spend, staff count, delivery time, customer ratings, branches, regions, and store types**.

The project follows the concepts covered in **Day 13 – Exploratory Data Analysis**.

---

## 🎯 Objectives

* Understand the structure and characteristics of the dataset.
* Perform descriptive and summary statistical analysis.
* Identify missing values and duplicate records.
* Analyze numerical and categorical variables.
* Study distributions using visualizations.
* Compare performance across branches, regions, and store types.
* Analyze relationships between important numerical variables.
* Create and interpret a correlation matrix.
* Identify the major factors associated with restaurant profitability.
* Generate meaningful, data-driven business observations.

---

## 🛠️ Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **Jupyter Notebook / Google Colab**

---

## 📊 EDA Workflow

### 1. Data Loading

The dataset is loaded using Pandas and inspected to understand its structure.

### 2. Data Inspection

The notebook examines:

* Number of rows and columns
* Column names
* Data types
* Missing values
* Duplicate records
* Unique categorical values

### 3. Descriptive Statistics

Statistical summaries are generated for numerical variables using functions such as:

* `describe()`
* `mean()`
* `median()`
* `min()`
* `max()`
* `std()`

### 4. Distribution Analysis

Histograms and boxplots are used to study the distributions and variability of:

* Customers
* Revenue
* Profit
* Marketing Spend
* Staff Count
* Delivery Time
* Customer Rating

### 5. Performance Comparison

Restaurant performance is compared across:

* Individual branches
* Regions
* Store types
* Promotion status

### 6. Correlation Analysis

A correlation matrix and heatmap are used to identify relationships between numerical variables.

Particular attention is given to the relationships between:

* Revenue and Profit
* Customers and Profit
* Marketing Spend and Profit
* Staff Count and Profit
* Delivery Time and Profit
* Customer Rating and Profit

---

## 🔍 Key Findings

The analysis produced several important observations:

1. **Revenue is the strongest predictor of Profit**, showing a very strong positive correlation with profit.

2. **Customer count has a strong positive relationship with Profit**, indicating that branches serving more customers generally generate higher profits.

3. **Premium stores perform better on average** in terms of revenue and profit compared with other store types.

4. **Bengaluru branches show strong average profitability**, while some other regions perform comparatively lower.

5. **Marketing spend has a moderate positive relationship with Profit**, suggesting that effective marketing investment can contribute to improved financial performance.

6. **Customer Rating has very little linear relationship with Profit**, indicating that higher ratings do not necessarily translate directly into higher profitability.

7. **Branch-level performance varies considerably**, highlighting the importance of location and operational factors.

8. **Revenue, customer volume, and store type are important factors to consider when evaluating restaurant performance.**

---

## 📈 Important Visualizations

The notebook includes:

* Numerical distribution plots
* Boxplots
* Branch performance comparisons
* Region-wise performance analysis
* Store-type comparisons
* Revenue vs Profit analysis
* Customer vs Profit analysis
* Marketing Spend vs Profit analysis
* Correlation heatmap
* Profit margin analysis
* Promotion-based comparisons
* Monthly performance analysis

---

## 📁 Project Structure

```text
Restaurant-Branch-Performance-EDA/
│
├── Day13_Restaurant_Branch_Performance_EDA.ipynb
├── Day13_Restaurant_Branch_Performance_Dataset.csv
└── README.md
```

---

## 💡 Business Insights

The analysis demonstrates that restaurant profitability is influenced by a combination of **sales volume, customer traffic, store format, marketing investment, and location**.

The strong relationship between revenue and profit suggests that increasing sales while maintaining operational efficiency can have a significant impact on profitability. However, customer satisfaction metrics such as ratings should also be monitored because profitability cannot be evaluated through financial variables alone.

---

## 🚀 How to Run

### Option 1 — Google Colab

1. Open Google Colab.
2. Upload `Day13_Restaurant_Branch_Performance_EDA.ipynb`.
3. Upload the CSV dataset.
4. Run all notebook cells.

### Option 2 — Jupyter Notebook

Clone or download this repository and open:

```text
Day13_Restaurant_Branch_Performance_EDA.ipynb
```

Install the required libraries if necessary:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

Then launch Jupyter Notebook:

```bash
jupyter notebook
```

---

## 📚 Learning Outcomes

Through this project, the following EDA concepts were practiced:

* Data inspection
* Data cleaning
* Descriptive statistics
* GroupBy analysis
* Aggregation
* Distribution analysis
* Outlier visualization
* Comparative analysis
* Correlation analysis
* Data visualization
* Business insight generation

---

## 👨‍💻 Author

**NAVNEET KAUR**

This project was created as part of a **Python & Data Analysis learning project** focusing on Pandas and Exploratory Data Analysis.

---

⭐ **If you found this project useful, consider giving the repository a star!**
