# Customer Shopping Behavior Analysis

## 1. Overview

This project focuses on analyzing customer shopping behavior to understand purchasing patterns, product preferences, and customer trends.

The project uses Python (Pandas) for data cleaning and analysis, SQL for querying and extracting insights, and Power BI for creating an interactive dashboard.

The main objective is to transform raw customer data into meaningful insights that support better business decisions.

## 2. Dataset

- **Total Records:** 3,900
- **Total Columns:** 19 (after cleaning)
- **Data Type:** Customer Shopping Behavior Data

Key attributes include:
- Customer ID, Age, Gender
- Product and Category
- Purchase Amount
- Location and Season
- Review Rating
- Shipping Type
- Discount Applied
- Payment Method
- Purchase Frequency

## 3. Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data processing |
| Pandas | Data cleaning and manipulation |
| PostgreSQL | Database management |
| SQL | Data querying and analysis |
| Power BI | Interactive dashboard creation |
| Jupyter Notebook | Executing Python code |

## 4. Project Workflow

### Step 1: Data Loading
- Imported the dataset into Python using Pandas.
- Explored the dataset structure and data types.

### Step 2: Data Cleaning
- Checked for missing values and duplicates.
- Handled missing review ratings using category-wise median values.
- Renamed columns into lowercase format.
- Created new columns:
  - `age_group`
  - `purchase_frequency_days`
- Removed redundant columns.

### Step 3: SQL Analysis
- Connected Python with PostgreSQL.
- Uploaded the cleaned dataset into the database.
- Used SQL queries to analyze customer purchasing behavior.
- Identified popular products, discount patterns, and shipping preferences.

### Step 4: Power BI Dashboard
- Connected the data to Power BI.
- Created KPIs and interactive visualizations.
- Analyzed customer demographics, purchasing trends, and product performance.

### Step 5: Project Report
- Summarized the analysis process and key findings.
- Documented important business insights.

## 5. Dashboard

The Power BI dashboard presents customer shopping insights through interactive charts and visualizations.

Key analysis areas:
- Customer demographics
- Product and category performance
- Purchase amount analysis
- Discount usage
- Shipping preferences
- Customer purchasing patterns

**Dashboard Preview:** Add your dashboard screenshot here.

## 6. Results & Insights

The analysis helps identify:
- Most frequently purchased products.
- Popular product categories.
- Customer purchasing patterns.
- Products with higher discount usage.
- Customer shipping and payment preferences.

These insights can help businesses understand customer behavior and improve their business strategies.

## 7. How to Run

### Prerequisites
- Python
- Jupyter Notebook
- PostgreSQL
- Power BI Desktop

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
```

### Step 2: Install Required Library

```bash
pip install pandas sqlalchemy psycopg2-binary
```

### Step 3: Run the Notebook

```bash
jupyter notebook
```

Open the notebook and execute the cells in order.

### Step 4: Run SQL Queries
- Create a PostgreSQL database.
- Connect the database.
- Upload the cleaned dataset.
- Execute the SQL queries.

### Step 5: Open Power BI Dashboard

Open the `.pbix` file in Power BI Desktop to explore the dashboard.

## 8. Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── dataset/
├── notebooks/
│   └── customer_sales_data.ipynb
├── sql/
│   └── customer_analysis.sql
├── dashboard/
│   └── customer_dashboard.pbix
├── report/
│   └── analysis_report.pdf
└── README.md
```

## 9. Conclusion

This project demonstrates an end-to-end data analytics workflow using Pandas, SQL, PostgreSQL, and Power BI. It provides practical experience in cleaning data, analyzing customer behavior, writing SQL queries, and presenting insights through interactive dashboards.



