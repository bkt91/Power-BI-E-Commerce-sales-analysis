# 📊 E-Commerce Sales Analysis | Power BI Dashboard

An interactive Power BI dashboard that analyses 2023 e-commerce orders and answers one business question: **are we hitting our sales targets, and where is performance strong or weak?**


---

## 🎯 Business Problem

The sales leadership team wants to track:

- How much revenue and how many orders were generated in 2023
- Whether the company, each sales team, each manager and each sales person (POC) met their annual target
- Which countries, order channels and customer categories drive sales
- How sales and orders trend month by month

---

## 📁 Dataset

Source file: `E-Commerce_Orders.xlsx` (3 sheets)

| Sheet | Rows | Description |
|---|---|---|
| **Orders** | 2,500 | Order ID, Customer ID, Customer Country, Order Datetime, Order Source, Sales POC, Order Value (Jan 1 – Dec 31, 2023) |
| **Customers** | 2,500 | Customer ID, Country, Gender, Age, Category (A–E) |
| **Sales Targets** | 92 | Sales POC, Sales Manager, Sales Team, 2023 Sales Target |

**Scope:** 14 countries, 92 sales POCs, 30 sales managers, 5 sales teams, 1,453 customers who placed orders.

---

## 🔑 Key Insights

| Metric | Result |
|---|---|
| Total sales | **$12.28M** |
| Total orders | **2,500** |
| Average order value | **$4,910** |
| Sales target | **$12.81M** |
| Target achieved | **95.8%** |

- **Only 1 of 5 teams beat its target:** Alpha reached 104.7%. Delta was lowest at 86.6%. Gamma (96.9%), Beta (93.1%) and Epsilon (91.9%) fell short.
- **37 of 92 sales POCs** beat their individual targets; 55 did not.
- **The USA is the largest market** at about 35% of total sales ($4.27M).
- **Sales are spread evenly across order channels:** App 26%, Website 25%, WhatsApp 25%, Other 24%.
- **November was the peak month** at about $1.2M in sales.
- Customer category E has no orders, so only categories A–D appear in sales charts.

---

## 🧱 Data Model

A simple star-style model with three tables:

```
Customers (1) ───< Orders (M) >─── (1) Sales Targets
 Customer ID                        Sales POC
```

- `Orders → Customers` on **Customer ID** (many-to-one, single direction)
- `Orders → Sales Targets` on **Sales POC** (many-to-one, single direction)

![Data Model](images/data-model.png)

---

## 🧮 Key DAX Measures

```DAX
Total sales value = SUM(Orders[Order Value])

Total Orders = DISTINCTCOUNT(Orders[Order ID])

Average Order value = DIVIDE([Total sales value], [Total Orders])

Total Sales Target = SUM('Sales Targets'[Sales Target])

-- Sales used for target comparison: ignores slicers that don't apply to targets
Sales (Target Basis) =
CALCULATE(
    [Total sales value],
    REMOVEFILTERS(Customers),
    REMOVEFILTERS(Orders[Order Source]),
    REMOVEFILTERS(Orders[Customer Country])
)

Target achieved % = DIVIDE([Sales (Target Basis)], [Total Sales Target])
```

---

## 💡 Key Lesson: Filter Context

My first version produced misleading target numbers. The relationship runs from `Sales Targets` to `Orders`, so a Country, Category or Order Source slicer filtered sales but **never filtered the target**. Selecting "USA" showed USA sales against the company's full-year target and reported roughly 33% achievement, when the true company figure was 95.8%.

**Fix:** targets belong to sales people, managers and teams, not to countries or categories. I built a `Sales (Target Basis)` measure with `CALCULATE` + `REMOVEFILTERS`, so target visuals always compare full-year sales with full-year targets, and removed the target from the customer-category chart.

---

## 🧹 Data Preparation (Power Query)

- Promoted headers and set correct data types
- Removed blank rows from Orders
- Replaced blank Order Source values (8 rows)
- Split Order Datetime into **Order Date** and **Order time**
- Combined manager first and last names into a single **Sales Manager** column
- Renamed `2023 Sales Target` to `Sales Target`

---

## 📈 Dashboard Contents

- **KPI cards:** Total Sales, Total Sales Target, Target Achieved %, Total Orders
- **Target performance:** by sales team, sales manager (Top N) and sales POC (Top N)
- **Sales and orders trend** by month
- **Map** of sales by customer country
- **Orders** by country and order source; sales share by order source
- **Sales by customer category**
- **Slicers:** Customer Country, Order Source, Customer Category

> Target visuals show full-year performance, so the Country, Order Source and Category slicers do not change them.

---

## 🛠️ Tools Used

- **Power BI Desktop**: data modelling and visualisation
- **Power Query**: data cleaning and transformation
- **DAX**: measures and filter-context logic
- **Excel**: source data

---

## 🚀 How to Open the Project

1. Download or clone this repository.
2. Open `E-Commerce.pbix` in Power BI Desktop.
3. If you see a data source error: **Home → Transform data → Data source settings → Change Source**, and point it to `data/E-Commerce_Orders.xlsx` on your computer.
4. Click **Refresh**.

---

## 🔮 Planned Improvements

- Add a dedicated Date table and time-intelligence measures
- Move the target visuals to a separate "Sales Team Performance" page
- Replace KPI visuals with clearer bar charts or a table
- Parameterise the file path in Power Query
- Add alt text and custom visual titles
- Move measures into a dedicated measures table

---

## 📂 Repository Structure

```
├── E-Commerce.pbix
├── data/
│   └── E-Commerce_Orders.xlsx
├── images/
│   ├── dashboard-overview.png
│   └── data-model.png
└── README.md
```

---

## 👤 Author

**Balkrishna Tripathi**
Mechanical engineer with 7+ years of industrial experience, moving into data analytics.

🔗 [LinkedIn](https://www.linkedin.com/in/your-profile) | 📧 your-email@example.com

*This is my first Power BI project, and feedback is welcome. Feel free to open an issue or connect with me.*# Power-BI-E-Commerce-sales-analysis
