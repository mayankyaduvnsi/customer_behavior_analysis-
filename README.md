# 🛍️ Customer Shopping Behavior Analysis

![Python](https://img.shields.io/badge/Python-Data%20Analysis-blue?logo=python)
![SQL](https://img.shields.io/badge/SQL-MySQL-orange?logo=mysql)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow?logo=powerbi)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-purple?logo=pandas)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

> A complete **Data Analytics Project** analyzing **customer shopping behavior** using **Python, SQL, and Power BI** to generate actionable business insights.

---

# 📌 Project Overview

This project explores **customer shopping behavior** using transactional data from **3,900 purchases** across multiple product categories.

The objective is to uncover insights related to:

- Customer spending patterns
- Product preferences
- Subscription behavior
- Revenue drivers

The results help businesses make **data-driven marketing and product decisions**.

---

# 📊 Dataset Overview

| Attribute | Description |
|---|---|
| Total Records | 3,900 |
| Columns | 18 |
| Data Type | Customer Transaction Data |
| Missing Values | 37 values in Review Rating |

### Key Features

👤 **Customer Demographics**
- Age
- Gender
- Location
- Subscription Status

🛒 **Purchase Details**
- Item Purchased
- Category
- Purchase Amount
- Season

📦 **Shopping Behavior**
- Discount Applied
- Promo Code Used
- Previous Purchases
- Frequency of Purchases

⭐ **Customer Feedback**
- Review Rating

🚚 **Logistics**
- Shipping Type

---

# ⚙️ Data Processing (Python)

Data cleaning and preprocessing were performed using **Python and Pandas**.

### Steps Performed

✔ Data loading using Pandas  
✔ Dataset exploration  
✔ Missing value treatment  
✔ Column renaming for consistency  
✔ Feature engineering  
✔ Data validation  
✔ Database integration

### Feature Engineering

New analytical features created:

| Feature | Purpose |
|---|---|
| `age_group` | Customer segmentation |
| `purchase_frequency_days` | Shopping behavior analysis |

Example code:

```python
import pandas as pd

df = pd.read_csv("shopping_data.csv")
df.info()
df.describe()
```

---

# 🧮 SQL Business Analysis

SQL queries were used to answer key business questions.

### Key Business Questions

1️⃣ Revenue comparison by **Gender**

2️⃣ High-spending customers who used **Discounts**

3️⃣ **Top 5 products by review rating**

4️⃣ Average purchase amount by **Shipping Type**

5️⃣ **Subscribers vs Non-Subscribers** spending comparison

6️⃣ Products highly dependent on **Discount sales**

7️⃣ Customer segmentation  
- New  
- Returning  
- Loyal

8️⃣ **Top 3 products per category**

9️⃣ Relationship between **Repeat Buyers & Subscriptions**

🔟 **Revenue contribution by Age Group**

---

# 📈 Power BI Dashboard

An interactive **Power BI dashboard** was created to visualize insights.

### Dashboard Features

📊 Revenue Analysis  
📊 Customer Segmentation  
📊 Product Performance  
📊 Subscription Insights  
📊 Age Group Analysis  
📊 Shipping Type Comparison  

### Example Visualizations

- Donut Chart → Subscription Distribution
- Bar Chart → Revenue by Gender
- Matrix → Top Products by Category
- KPI Cards → Total Revenue & Customers

---

# 💡 Key Insights

🔹 Subscribers generate **higher average revenue**

🔹 Loyal customers contribute significantly to **total sales**

🔹 Express shipping users show **higher purchase values**

🔹 Certain products rely heavily on **discount-driven sales**

🔹 Specific age groups dominate **revenue contribution**

---

# 🚀 Business Recommendations

### 1️⃣ Boost Subscription Adoption
Offer exclusive benefits and loyalty perks.

### 2️⃣ Build Customer Loyalty Programs
Reward repeat buyers with points and discounts.

### 3️⃣ Optimize Discount Strategy
Focus on targeted promotions.

### 4️⃣ Promote High-Rated Products
Use top-rated products in marketing campaigns.

### 5️⃣ Target High-Revenue Customer Segments
Focus marketing on high-spending age groups.

---

# 🛠️ Tech Stack

| Tool | Usage |
|---|---|
| 🐍 Python | Data cleaning & preprocessing |
| 📊 Pandas | Data manipulation |
| 🗄 SQL (MySQL/PostgreSQL) | Data analysis |
| 📈 Power BI | Dashboard & visualization |
| 📓 Jupyter Notebook | Analysis environment |

---

# 🔄 Project Workflow

```
Raw Dataset
     ↓
Data Cleaning (Python)
     ↓
Feature Engineering
     ↓
SQL Business Analysis
     ↓
Power BI Dashboard
     ↓
Business Insights
```

---

# 📁 Project Structure

```
Customer-Shopping-Behavior-Analysis
│
├── dataset
│   └── shopping_data.csv
│
├── python-analysis
│   └── data_cleaning.ipynb
│
├── sql-queries
│   └── business_analysis.sql
│
├── powerbi-dashboard
│   └── shopping_behavior_dashboard.pbix
│
└── README.md
```
