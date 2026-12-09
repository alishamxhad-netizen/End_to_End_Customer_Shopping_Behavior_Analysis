# Customer Shopping Behavior Analysis

An end-to-end data analytics project that turns raw retail customer data into business insights, using **Python**, **MySQL** and **Power BI**.

![Dashboard preview](Dashboard/dashboard_preview.png)

---

## Business Problem

A retail company has noticed changing purchase patterns across demographics, product categories and sales channels. Management wants to know which factors (discounts, reviews, seasons, shipping and payment choices, subscriptions) drive purchases and repeat buying.

**Core question:** *How can the company use customer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?*

---

## Dataset

- **Rows:** 3,900 customers (one row per customer and their latest purchase)
- **Columns:** 18 in the raw file (19 after cleaning and feature engineering)
- **File:** `Data/customer_shopping_behavior.csv`

| Group | Columns |
|---|---|
| Customer | `customer_id`, `age`, `gender`, `location` |
| Product | `item_purchased`, `category`, `size`, `color`, `season` |
| Transaction | `purchase_amount`, `payment_method`, `shipping_type`, `discount_applied` |
| Engagement | `review_rating`, `subscription_status`, `previous_purchases`, `frequency_of_purchases` |

The dataset has no full transaction history, only the count of previous purchases and how often a customer shops, so the analysis is a snapshot of customer behavior.

---

## Tech Stack

| Stage | Tool |
|---|---|
| Data cleaning and EDA | Python (pandas) |
| Database | MySQL (via SQLAlchemy and PyMySQL) |
| Business analysis | SQL (CTEs, subqueries, window functions) |
| Visualization | Power BI |

---

## Repository Structure

```
End_to_end_Analysis/
├── Dashboard/
│   └── End_to_end.pbix                      # Power BI dashboard
├── Data/
│   └── customer_shopping_behavior.csv       # Raw dataset
├── Notebook/
│   └── main.ipynb                           # Cleaning, EDA and MySQL load
├── Reports/
│   └── Customer_Behavior_Project_Report.pdf # Detailed project report
├── sql/
│   └── customer_behavior_sql_queries.sql    # 10 business queries
├── main.py                                  # Script version of the notebook
└── README.md
```

---

## Project Workflow

### 1. Data cleaning and feature engineering (Python)
- Loaded the data with pandas and inspected it with `head()`, `info()` and `describe(include='all')`.
- Found **37 missing values** in `review_rating` and filled them with the **median rating of each product category**, not the overall median, so that categories are not biased by each other.
- Converted all column names to **snake_case** and renamed `purchase_amount_(usd)` to `purchase_amount`.
- Created **`age_group`** (young, adult, middle-aged, senior) using `pd.qcut` into four equal-sized quartile groups.
- Created **`purchase_frequency_days`** by mapping the text frequency (weekly, fortnightly, monthly, quarterly, annually and so on) to the number of days between purchases.
- Verified that `discount_applied` and `promo_code_used` were identical for every row, then dropped the redundant `promo_code_used`.
- Loaded the cleaned data into a MySQL table named `customer`.

### 2. Business analysis (SQL)
Ten business questions answered in `sql/customer_behavior_sql_queries.sql`:

| # | Business question | SQL concepts |
|---|---|---|
| 1 | Revenue from male vs female customers | `SUM`, `GROUP BY` |
| 2 | Discount users who still spent more than the average | Subquery |
| 3 | Top 5 products by average review rating | `AVG`, `ROUND`, `ORDER BY`, `LIMIT` |
| 4 | Average spend: Standard vs Express shipping | `AVG`, `IN` |
| 5 | Do subscribers spend more? | `COUNT`, `AVG`, `SUM` |
| 6 | Top 5 products by discount rate | `CASE WHEN` |
| 7 | Segment customers into New, Returning and Loyal | CTE, `CASE` |
| 8 | Top 3 products in each category | CTE, `ROW_NUMBER() OVER (PARTITION BY ...)` |
| 9 | Are repeat buyers (5+ previous purchases) subscribing? | `WHERE`, `GROUP BY` |
| 10 | Revenue contribution by age group | `SUM`, `GROUP BY` |

### 3. Interactive dashboard (Power BI)
Connected directly to the MySQL `customer` table. The dashboard contains:
- **KPI cards:** Number of Customers, Average Purchase Amount, Average Review Rating
- **Donut chart:** share of customers by subscription status
- **Column charts:** Revenue by Category, Sales by Category
- **Bar charts:** Revenue by Age Group, Sales by Age Group
- **Slicers:** Subscription Status, Gender, Category, Shipping Type

---

## Key Insights

- **Customer base:** 68% of customers are male (2,652 of 3,900), so campaigns for female customers have the most room to grow.
- **Average order:** The average purchase is about **$59.76** and the average review rating is about **3.75 out of 5**.
- **Shipping:** Express shipping customers spend more on average than standard shipping customers.
- **Subscriptions:** Subscribers and non-subscribers spend a similar amount per purchase. Most customers are not subscribed, so non-subscribers generate more total revenue.
- **Repeat buyers:** Most repeat buyers (more than 5 previous purchases) are not subscribed, which suggests the subscription offer is not attractive enough.
- **Loyalty:** The majority of customers fall into the Loyal segment.
- **Age:** The young age group contributes the highest revenue, followed by the middle-aged and senior groups.
- **Discounts:** Some products depend heavily on discounts to sell, while a different set of products receives consistently high ratings.

## Business Recommendations

1. **Redesign the subscription offer** with stronger perks for repeat buyers, since most of them are not subscribed.
2. **Invest in faster delivery options**, because express shipping customers spend more.
3. **Feature highly rated products** in marketing campaigns and consider premium pricing for them.
4. **Review discount dependency** for products that sell mostly with discounts, to protect margins.
5. **Run targeted campaigns** by age group and gender, especially to grow the smaller female customer segment.
6. **Reward loyal customers** with early access and exclusive offers to keep them engaged.

---

## How to Run

**Requirements:** Python 3.9+, MySQL 8+ (the queries use window functions), Power BI Desktop

```bash
pip install pandas sqlalchemy pymysql
```

1. Create a database in MySQL:
   ```sql
   CREATE DATABASE customer_behaviour;
   ```
2. In `Notebook/main.ipynb` (or `main.py`), update the CSV path and the MySQL credentials. Use an environment variable for the password instead of typing it into the file:
   ```python
   import os
   password = os.getenv("MYSQL_PASSWORD")
   ```
3. Run the notebook to clean the data and load it into the `customer` table.
4. Run the queries in `sql/customer_behavior_sql_queries.sql` in MySQL Workbench or any MySQL client.
5. Open `Dashboard/End_to_end.pbix` in Power BI Desktop and refresh the data source so it points to your MySQL database.

---

## Skills Demonstrated

Data cleaning · Feature engineering · Missing value imputation · SQL (CTEs, subqueries, window functions) · Business problem solving · KPI design · Dashboard design · Data storytelling

---

## Author

**Shamshad Ali**
M.Sc. Data Science and Applied Statistics
[LinkedIn](https://www.linkedin.com/in/shamshad-ali-pk)
