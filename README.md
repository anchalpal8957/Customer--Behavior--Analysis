# Customer Shopping Behavior Analysis

An end-to-end data analytics project exploring customer purchasing patterns, product performance, discounts, subscriptions, shipping preferences, and customer segments using **Python, PostgreSQL, and Power BI**.

## Project Overview

This project analyzes a customer shopping behavior dataset to turn transactional and customer-level attributes into business-focused insights. The workflow covers data inspection and cleaning, feature engineering, exploratory data analysis, SQL-based business analysis, and dashboard reporting.

## Repository Structure

```text
customer-shopping-behavior-analysis/
├── data/
│   └── README.md
├── notebooks/
│   └── customer_shopping_behavior_analysis.ipynb
├── sql/
│   └── analysis_queries.sql
├── dashboard/
│   └── customer_behavior_dashboard.pbix
├── images/
│   └── README.md
├── .gitignore
├── .env.example
├── requirements.txt
└── README.md
```

## Tools & Technologies

- **Python:** pandas, matplotlib
- **Jupyter Notebook:** data preparation and exploratory analysis
- **PostgreSQL:** querying and business analysis
- **SQLAlchemy / psycopg2:** Python-to-PostgreSQL connection
- **Power BI:** interactive dashboard and visual reporting

## Project Workflow

1. **Data loading and inspection** — load the CSV into pandas and inspect columns, data types, summary statistics, missing values, duplicates, and categorical distributions.
2. **Data cleaning and preparation** — fill missing review ratings using category-level medians; standardize column names; remove the redundant `promo-code-used` field after checking it against `discount-applied`.
3. **Feature engineering** — create an `age_group` field and map purchase frequency labels to approximate day intervals.
4. **Exploratory data analysis** — analyze category sales, age-group spending, gender behavior, seasonal sales, subscription status, discount usage, product ratings, and shipping preferences.
5. **SQL analysis** — run 10 business-focused queries in PostgreSQL.
6. **Dashboarding** — explore the Power BI report included in `dashboard/`.

## Business Questions

The notebook and SQL scripts address questions such as:

- Which product categories generate the most sales?
- Which age groups and genders contribute most to sales?
- Does subscription status relate to average spending and total sales?
- How does discount usage relate to purchase amount?
- Which products receive the highest average ratings?
- Which shipping methods are most frequently selected?
- Which products have the highest discount rates?
- How can customers be grouped into new, returning, and loyal segments?
- What are the top-selling products within each category?
- How do repeat purchases relate to subscription status?

## SQL Analysis

The SQL script contains 10 queries covering:

1. Revenue by gender
2. Discount users whose purchase amount is at least the overall average
3. Top five products by average review rating
4. Average purchase amount by Standard and Express shipping
5. Average spend and total sales by subscription status
6. Products with the highest discount-use percentage
7. New, returning, and loyal customer segments
8. Top three products within each category
9. Subscription status among repeat buyers
10. Sales contribution by age group

**Note:** The source dataset uses `purchase_amount` as the transaction amount. This repository therefore describes sales/purchase amount and does not claim profit or net revenue, because cost and refund fields are not present in the supplied project files.

## Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/customer-shopping-behavior-analysis.git
cd customer-shopping-behavior-analysis
```

### 2. Set up Python

```bash
python -m venv .venv
```

Activate the environment:

**Windows**
```bash
.venv\Scripts\activate
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Add the dataset

Place the source CSV file in the `data/` folder. Update the notebook's `pd.read_csv(...)` path to:

```python
df = pd.read_csv("../data/customer_shopping_behavior.csv")
```

The CSV itself is not included in this repository package because it was not among the files supplied for this build.

### 4. Run the notebook

```bash
jupyter notebook
```

Open `notebooks/customer_shopping_behavior_analysis.ipynb` and run the cells in order.

### 5. Configure PostgreSQL (optional)

Create a PostgreSQL database named `customer_behavior`, then set the connection variables in your environment. Example variable names are listed in `.env.example`.

Do not commit `.env` files, passwords, tokens, or other credentials. The notebook reads connection details from environment variables.

The notebook writes the prepared dataframe to a table named `customer` using SQLAlchemy. Run the queries in `sql/analysis_queries.sql` against that table.

### 6. Open the Power BI report

Open `dashboard/customer_behavior_dashboard.pbix` in Power BI Desktop. If the report prompts for a data source or credentials, configure the PostgreSQL connection for your own environment and refresh the data.

## Dashboard

The Power BI report is included as a `.pbix` file. To add a visual preview to this README, export a screenshot from Power BI Desktop and save it as:

`images/dashboard_preview.png`

Then replace this note with:

```markdown
![Customer Behavior Dashboard](images/dashboard_preview.png)
```

## Important Notes & Limitations

- The CSV dataset was not included in the uploaded files; add it locally before running the notebook.
- The notebook's original database password has been removed from this GitHub-ready copy. Configure your own credentials through environment variables.
- The age groups are created using quartiles (`pd.qcut`), so group boundaries depend on the dataset.
- Purchase-frequency labels are mapped to approximate day values for analysis.
- The project analyzes purchase amounts; it does not calculate profit, margin, or net revenue.
- Validate the SQL column names against the actual PostgreSQL table schema before execution. The notebook normalizes column names to lowercase and hyphenated names.

## Future Improvements

- Add a documented data dictionary and dataset source.
- Add a reproducible database setup script.
- Add automated data-quality checks and tests.
- Add more dashboard pages for customer retention and product performance.
- Add verified business findings after reviewing the actual notebook outputs and dashboard results.

## Author

**Anchal Pal**

Data Analytics | Python | SQL | PostgreSQL | Power BI

---

If you found this project useful, feel free to star the repository.
