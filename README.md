# E-commerce Sales Analysis using SQL, SQLite & Python

## Project Overview

This project analyses a Brazilian e-commerce dataset using SQL, SQLite, Python, Pandas, and Matplotlib.

The goal is to answer real business questions related to sales performance, customer behaviour, product categories, seller performance, payment methods, delivery performance, and revenue trends.

The project demonstrates a complete data analysis workflow, from importing multiple CSV files into a SQLite database to writing SQL queries, creating visualisations, and presenting business insights.

---

## Technologies Used

- Python
- SQLite
- SQL
- Pandas
- Matplotlib
- Jupyter Notebook
- Git
- GitHub

---

## Dataset

The dataset contains information about:

- Customers
- Orders
- Order Items
- Products
- Sellers
- Payments
- Reviews
- Geolocation

Source:
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

---

## Project Structure

```
ecommerce-python-sql-analysis/
│
├── data/
│   └── CSV datasets
│
├── database/
│   └── ecommerce.db (generated locally)
│
├── notebooks/
│   └── analysis.ipynb
│
├── queries/
│   └── queries.sql
│
├── images/
│   └── charts
│
├── requirements.txt
│
└── README.md
```

---

## Business Questions Answered

This project investigates questions such as:

- Which payment methods generate the highest revenue?
- Which product categories generate the most sales?
- Which states have the highest average order value?
- Which product categories have the highest average selling price?
- Which product categories receive the most customer reviews?
- Which sellers achieve the highest customer ratings?
- Does on-time delivery affect customer satisfaction?
- How has monthly revenue changed over time?

---

## Business Insights

- Credit cards generated the highest payment value.
- Beauty & Health and Watches & Gifts were the highest revenue-generating product categories.
- Some Brazilian states consistently recorded higher average order values.
- Premium product categories achieved significantly higher average selling prices.
- Product categories with higher sales also tended to receive more customer reviews.
- Sellers with at least 20 reviews achieved average ratings close to 5.0.
- Orders delivered on time received substantially higher review scores than late deliveries.
- Monthly revenue showed strong business growth throughout 2017 before stabilising in 2018.

---

## Example Visualisations

### Payment Method Analysis

![Payment Method Analysis](images/payment_method_analysis.png)

---

### Top Product Categories by Revenue

![Top Product Categories by Revenue](images/top_product_categories_revenue.png)

---

### Average Order Value by State

![Average Order Value by State](images/average_order_value_by_state.png)

---

### Delivery Status vs Review Score

![Delivery Review Score](images/delivery_review_score.png)

---

### Monthly Revenue Trend

![Monthly Revenue Trend](images/monthly_revenue_trend.png)

---

## Skills Demonstrated

- SQL JOINs
- GROUP BY
- HAVING
- CASE statements
- Common Table Expressions (CTEs)
- Aggregate functions
- SQLite database creation
- Data cleaning
- Business analysis
- Data visualisation
- Git & GitHub workflow

---

## How to Run

Clone the repository

```bash
git clone https://github.com/YourUsername/ecommerce-python-sql-analysis.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Open the notebook

```bash
jupyter notebook notebooks/analysis.ipynb
```

---

## Author

**Mohamad Khawatmi**

Applied Data Science Student

GitHub:
https://github.com/Muhammadkhawatmi

LinkedIn:
(https://www.linkedin.com/in/muhammad-khawatmi-9a87b922a/)