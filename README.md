# pyspark-store-sales-analysis
Online store sales analysis in PySpark and Spark SQL: cleaning, joins, window functions and partitioned Parquet output.
# 🛒 Online Store Sales Analysis (PySpark)

![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-4.x-E25A1C?logo=apachespark&logoColor=white)
![Spark SQL](https://img.shields.io/badge/Spark%20SQL-analytics-orange)
![Parquet](https://img.shields.io/badge/Output-Parquet-2563EB)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

Analyse online store orders with PySpark and Spark SQL: clean messy data, join tables, rank products with window functions, and save results as partitioned Parquet. ⚡

> 📌 All data is synthetic practice data created for learning.

## 🎯 Business problem
The store manager wants to know where revenue comes from, which products and cities perform best, how returns and cancellations affect revenue, and how sales trend by month.

## 🗂️ Data
| File | Rows | Notes |
|---|---|---|
| `orders.csv` | 60,300 | 300 duplicate orders, 400 missing payments, mixed-case statuses |
| `products.csv` | 40 | category and unit price |
| `customers.csv` | 3,000 | city and segment |

## 🔧 Method
1. 📥 **Load** the CSVs with an explicit schema.
2. 🔍 **Check quality:** duplicates, missing values, inconsistent labels.
3. 🧹 **Clean:** `dropDuplicates`, `initcap` on status, `fillna` for payment (leaves 60,000 orders).
4. 🔗 **Join** orders, products and customers, then calculate revenue after discount.
5. 📊 **Analyse:** KPIs, revenue by category, city and payment method, top 3 products per category (`dense_rank` window), monthly running total, return rate.
6. 🧾 **Spark SQL:** the same question answered in SQL.
7. 💾 **Save** delivered orders as Parquet partitioned by month.

## 📈 Results
| Measure | Value |
|---|---|
| ✅ Delivered orders | 50,904 |
| 💰 Delivered revenue | Rs.343.8 million |
| 🧺 Average order value | Rs.6,754 |
| 📦 Order status | Delivered 84.8%, Returned 8.1%, Cancelled 7.1% |
| 🥇 Top category | Beauty (Rs.106.8M) |
| 💳 Top payment method | UPI (Rs.153.6M) |
| ↩️ Return rate | about 8% in every category |

📅 October looks lower only because the data ends on 28 October.

## 📁 Files
- 📓 `PySpark_Store_Sales_with_charts.ipynb`: notebook with outputs and charts
- 📄 `PySpark_Project_Code_and_Charts.pdf`: the same notebook as a PDF
- 🗃️ `orders.csv`, `products.csv`, `customers.csv`: the data

## ▶️ Run it
```
pip install pyspark pandas matplotlib jupyter
jupyter notebook PySpark_Store_Sales_with_charts.ipynb
```
☕ Java must be installed, and the three CSV files must be in the same folder as the notebook.

## ⚠️ Limitations
- Synthetic data, so the numbers won't match a real store.
- Runs in local mode on one machine, with no cluster tuning.
- At 60K rows pandas would also work. This project is practice for larger data.
