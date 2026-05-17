# Customer Behavior Analysis: Data-to-Insights Workflow 📊

## 📌 Project Overview
This project is an end-to-end data analytics solution designed to understand how customers interact with products and services. By analyzing shopping habits, demographics, and satisfaction levels, I have transformed raw data into actionable business intelligence to help organizations reduce churn and improve sales performance.

## 🛠 Tech Stack & Tools
* **Programming:** Python (Pandas, NumPy, Matplotlib, Seaborn)
* **Database:** PostgreSQL (Data modeling and complex querying)
* **Visualization:** Power BI (Interactive Dashboards & DAX)
* **Environment:** Google Colab / Jupyter Notebook

## ⚙️ Project Workflow
1.  **Data Cleaning & Preprocessing (Python):** * Handled missing values (imputed review ratings using median per category).
    * Standardized column names and data types for consistency.
    * Feature Engineering: Created "Age Groups" and converted purchase frequency into numerical "Days" (e.g., Weekly = 7).
2.  **Database Management (SQL):** * Integrated cleaned data into PostgreSQL.
    * Wrote optimized SQL queries to extract key performance indicators (KPIs).
3.  **Data Visualization (Power BI):** * Built an interactive dashboard to track customer segments, payment preferences, and category trends.
    * Analyzed the correlation between discounts and customer satisfaction ratings.

## 📈 Key Insights & Findings
* **Customer Attrition:** Identified specific demographics with the highest churn risk.
* **Purchasing Patterns:** Determined that "Middle-aged" adults contribute the highest revenue in specific product categories.
* **Satisfaction Drivers:** Analyzed how frequency of purchases impacts review ratings and long-term loyalty.

## 📂 Repository Structure
* `customer_behavior_analysis.ipynb`: Full Python code for EDA and cleaning.
* `customer_behavior_analysis.sql`: SQL scripts for database integration and analysis.
* `customer_behavior_dashboard.pbix`: Interactive Power BI dashboard file.
* `Reports/`: Comprehensive PDF analysis and stakeholder presentation.

## 🚀 How to Use
1. Clone the repository.
2. Run the SQL script to set up the database.
3. Open the Jupyter Notebook to see the data cleaning process.
4. Open the `.pbix` file in Power BI Desktop to explore the visuals.
