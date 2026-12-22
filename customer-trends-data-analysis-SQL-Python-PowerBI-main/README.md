# 🛍️ Customer Shopping Behavior Analysis | Python, SQL & Power BI

## 📌 Project Overview

This project focuses on analyzing customer shopping behavior to identify purchasing patterns, understand customer preferences, and generate actionable business insights.

Using a dataset containing **3,900 customer shopping records**, this project demonstrates an end-to-end data analytics workflow, covering data cleaning, exploratory data analysis, SQL-based business analysis, and interactive dashboard development.

The objective is to transform raw customer data into meaningful insights that can help businesses improve customer engagement, optimize marketing strategies, and make data-driven decisions.

## 🎯 Project Objectives

- Analyze customer purchasing patterns across different demographics and product categories.
- Identify customer segments based on age groups and purchase frequency.
- Understand the impact of discounts and promotional offers on purchasing behavior.
- Analyze customer subscription behavior and product ratings.
- Identify trends that can support customer retention and business growth.
- Present key findings through an interactive Power BI dashboard.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning, preprocessing and EDA |
| Pandas & NumPy | Data manipulation and transformation |
| Jupyter Notebook | Exploratory Data Analysis |
| PostgreSQL | Database management and SQL analysis |
| SQL | Business queries and insight extraction |
| Power BI | Interactive dashboard and visualization |
| Git & GitHub | Version control and project management |

## 🔄 Project Workflow

### 1. Data Collection & Exploration (Python)

- Imported the customer shopping dataset into Jupyter Notebook.
- Explored dataset dimensions, data types and statistical summaries.
- Identified missing values, duplicate records and inconsistencies.
- Examined customer demographics, product categories and purchasing patterns.

### 2. Data Cleaning & Preprocessing (Python)

- Handled missing values and performed data quality checks.
- Cleaned and transformed columns for further analysis.
- Created new features such as:
  - Age Group
  - Purchase Frequency
- Prepared the cleaned dataset for database integration.

### 3. Data Analysis (PostgreSQL)

Loaded the processed dataset into PostgreSQL and performed business-oriented analysis using SQL.

**SQL concepts implemented:**
- SELECT, WHERE, ORDER BY and GROUP BY
- Aggregate functions (SUM, AVG, COUNT, MIN, MAX)
- CASE statements
- Joins
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions
- Customer segmentation and ranking

**Business questions explored:**

- Which product categories generate the highest customer engagement?
- How does purchasing behavior vary across different age groups?
- Which customers demonstrate frequent purchasing behavior?
- What is the relationship between discounts and purchasing patterns?
- How does subscription status influence customer behavior?
- Which products receive the highest customer ratings?
- Which customer segments offer opportunities for improved retention?

### 4. Dashboard Development (Power BI)

Developed an interactive Power BI dashboard to communicate key findings and support business decision-making.

**Dashboard features:**
- Customer behavior overview.
- Demographic and age-group analysis.
- Product category analysis.
- Purchase frequency analysis.
- Discount and subscription analysis.
- Interactive slicers and filters.
- KPI cards and visual comparisons.

### 5. Business Insights & Recommendations

The analysis helps identify opportunities for:

- Improving customer retention strategies.
- Designing targeted marketing campaigns.
- Optimizing discount and promotional strategies.
- Understanding customer preferences across demographic groups.
- Improving customer engagement through subscription programs.

## 📊 Key Skills Demonstrated

- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- SQL Query Writing & Optimization Fundamentals
- Relational Database Management
- Customer Segmentation
- Business Intelligence
- Data Visualization
- Analytical Thinking & Problem Solving
- Business Insight Generation

## 📂 Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── data/
│   └── customer_shopping_behavior.csv
│
├── notebooks/
│   └── Customer_Shopping_Behavior_Analysis.ipynb
│
├── sql/
│   └── customer_behavior_sql_queries.sql
│
├── dashboard/
│   └── customer_behavior_dashboard.pbix
│
├── images/
│   └── dashboard_preview.png
│
└── README.md
```

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Customer-Shopping-Behavior-Analysis
```

### Step 2: Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn sqlalchemy psycopg2-binary jupyter
```

### Step 3: Run the Python Notebook

Open Jupyter Notebook:

```bash
jupyter notebook
```

Run `Customer_Shopping_Behavior_Analysis.ipynb` to explore, clean and preprocess the dataset.

### Step 4: Perform SQL Analysis

- Create a PostgreSQL database.
- Load the cleaned dataset into PostgreSQL.
- Configure the database connection.
- Execute the queries available in `customer_behavior_sql_queries.sql`.

### Step 5: Explore the Power BI Dashboard

- Open `customer_behavior_dashboard.pbix` using Power BI Desktop.
- Configure the database connection if required.
- Explore the interactive dashboard and business insights.

## 📈 Project Outcome

This project demonstrates how Python, PostgreSQL and Power BI can work together to build an end-to-end analytics solution.

It bridges the gap between raw customer data and business intelligence by transforming customer shopping records into meaningful insights that support better business decisions.

## 👨‍💻 Author

**Eshan Gowda D K**

B.E. – Artificial Intelligence and Machine Learning

B.M.S. College of Engineering



⭐ If you find this project useful, feel free to explore the repository and share your feedback!

**Built with Python | PostgreSQL | Power BI**
