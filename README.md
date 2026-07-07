# Superstore Sales & Profitability Analysis

An end-to-end data analytics project on the Superstore retail dataset (9,994 orders), covering data cleaning, database normalization, exploratory data analysis, and an interactive Power BI dashboard.

## Tools & Technologies
- **Python** (Pandas, NumPy) — data cleaning and feature engineering
- **MySQL** — database design, normalization, SQL querying, window functions
- **Matplotlib / Seaborn** — exploratory data analysis and visualization
- **Power BI** — interactive dashboard and DAX measures

## Project Structure
```
├── data_cleaning.ipynb          # Phase 1: Python data cleaning
├── EDA & Visual insights.ipynb  # Phase 3: EDA visualizations
├── Superstore Sales & Profitability Dashboard.pbix   # Phase 4: Power BI dashboard
└── README.md
```
(SQL queries from Phase 2 were run directly in MySQL Workbench.)

## Workflow

**1. Data Cleaning (Python)**
- Standardized column names, handled mixed date formats
- Engineered derived columns: `ship_duration`, `profit_margin`, `order_year`/`order_month`, `discount_category`
- Caught and fixed a bug where `ship_duration` was computed as `ship_date - ship_date` instead of `ship_date - order_date`, flagged via a zero-variance check in `.describe()`

**2. Database Design & SQL (MySQL)**
- Normalized the flat dataset into `customers`, `products`, and `orders` tables
- Discovered that city/state/region are order-level (shipping) attributes, not stable customer attributes — verified via `GROUP BY` + `HAVING` checks before finalizing schema
- Resolved duplicate `product_id` entries (same ID mapped to two different product names) using a CTE + `ROW_NUMBER()` to keep the most frequent name
- Practiced JOINs, aggregations, and window functions (`RANK()`, `ROW_NUMBER() OVER (PARTITION BY ...)`)

**3. Exploratory Data Analysis (Matplotlib/Seaborn)**
- Profit by sub-category, sales vs. profit by region, monthly sales trend, distribution/outlier analysis, correlation heatmap

**4. Power BI Dashboard**
- KPI cards (Sales, Profit, Orders, Profit Margin %) with a custom DAX measure
- Interactive slicers (Category, Region) with cross-filtering
- Geographic map of sales by state

## Key Insights
- **Copiers** is the most consistently profitable sub-category across every region; **Tables** and **Bookcases** run at a loss in most regions.
- **Discount has a strong negative correlation (-0.86) with profit margin** — far stronger than its correlation with raw profit (-0.22), showing that discount erodes margin percentage much more directly than it affects absolute profit dollars.
- Sales show a **clear seasonal peak in December** each year, with a dip in January–February.
- Sales distribution is **right-skewed** — most orders are low-value, with a small number of high-value orders (mostly Technology) pulling the mean upward.
- Overall profit margin: **~12.5%**.

## Data Quality Issues Solved
This project involved real-world data debugging rather than working with a pre-cleaned dataset:
- A silent bug in date-difference calculation, caught via sanity checks rather than assumed correct
- Non-unique `customer_id` locations, requiring verification of which columns were true customer attributes vs. order attributes
- Duplicate `product_id` mapped to different product names, resolved with a ranking approach rather than dropped arbitrarily

## Dataset
Superstore dataset, 9,994 rows, standard retail sales data (Sales, Profit, Discount, Region, Category, etc.)
