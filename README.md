# Synthetic E-commerce Twin
### End-to-End E-commerce Data Analytics Project

An end-to-end e-commerce analytics project that explores customer behavior, purchasing patterns, product performance, revenue trends, returns, website conversion and customer support using Python, DuckDB, SQL and Microsoft Excel.

The project uses a fully synthetic e-commerce dataset containing approximately 14.3 million records across seven relational tables.

---

## 1. Project Overview

The objective of this project is to analyze a synthetic e-commerce business and transform raw transactional data into meaningful business insights.

The analysis focuses on:

- Customer segmentation and purchasing behavior
- Customer retention and cohort analysis
- Revenue trends and growth analysis
- Product and category performance
- Product profitability
- Returns and refund analysis
- Website session and conversion analysis
- Customer support performance
- Data quality and financial reconciliation

The project follows an end-to-end analytics workflow, from raw Parquet data exploration to SQL analysis and an interactive Excel dashboard.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data exploration and analysis |
| Pandas | Data manipulation |
| DuckDB | Querying Parquet files |
| SQL | Business analysis and aggregations |
| Jupyter Notebook | Analysis environment |
| Microsoft Excel | Dashboard development |
| Git & GitHub | Version control and project publishing |

## 3. Dataset Description

**Dataset:** Free Synthetic E-commerce Twin 14M  
**Source:** [Hugging Face – HariJha](https://huggingface.co/datasets/HariJha/FreeEcommerceTwin14M)  
**Format:** Snappy-compressed Parquet  
**License:** CC BY-NC 4.0

The dataset contains seven relational tables:

| Table | Records | Description |
|---|---:|---|
| customers | 1,000,000 | Customer information and lifetime metrics |
| products | 50,000 | Product details, categories, prices and costs |
| sessions | 7,455,296 | Website sessions and conversion activity |
| orders | 1,075,683 | Customer orders and transaction details |
| order_items | 4,280,732 | Individual items within orders |
| returns | 400,293 | Product returns and refunds |
| support_tickets | 66,938 | Customer support interactions |

**Total records: 14,328,942**

The dataset is fully synthetic. It contains no real customers, businesses or transactions.

### Dataset Characteristics

- Foreign key relationships connect the seven tables.
- Order totals reconcile with their corresponding order items.
- Customer lifetime metrics are designed to reflect purchasing behavior.
- Customer segments influence sessions, conversion, basket size and spending.
- Returns are associated with product categories and customer support activity.

## 4. Project Structure

```text
Synthetic E-commerce Twin/
│
├── Data/
│   ├── Raw/
│   │   └── Parquet dataset files
│   │
│   └── Processed/
│       ├── ecommerce_analysis.xlsx
│       ├── executive_kpis.xlsx
│       └── analysis outputs
│
├── Excel/
│   └── Practice_Data.xlsx
│
├── notebooks/
│   └── 01_dataset_exploration.ipynb
│
├── reports/
│
├── README.md
└── .gitignore
```

Raw dataset files are excluded from this GitHub repository because of their size. They can be downloaded from the original Hugging Face dataset page.

## 5. Analysis Performed

### Customer Analytics

- Customer distribution by segment.
- Customer lifetime spending analysis.
- Repeat purchase behavior.
- Customer retention analysis.
- Monthly cohort analysis.

### Revenue Analytics

- Monthly revenue trends.
- Month-over-month revenue growth.
- Quarterly revenue analysis.
- Quarter-over-quarter growth.
- Yearly revenue trends.
- Revenue contribution by customer segment.

### Product Analytics

- Top-performing products by revenue.
- Product category performance.
- Units sold and revenue comparison.
- Product-level gross profit and margin analysis.

### Returns Analytics

- Total returns and refund analysis.
- Return reasons.
- Return rates by product category.

### Session Analytics

- Website session analysis.
- Conversion rate by device.
- Conversion rate by acquisition channel.

### Customer Support Analytics

- Ticket status distribution.
- Ticket category analysis.
- Ticket priority analysis.
- Average resolution time.

### Data Quality Validation

- Duplicate primary key checks.
- Selected null-value checks.
- Foreign key integrity checks.
- Negative value validation.
- Order and order-item financial reconciliation.

## 6. Key Business Findings

The following findings were obtained from the analyzed dataset.

| Metric | Result |
|---|---:|
| Total Customers | 1,000,000 |
| Total Orders | 1,075,683 |
| Delivered Orders | 1,014,925 |
| Delivered Order Value | $463.93M |
| Average Order Value | $457.11 |
| Total Sessions | 7,455,296 |
| Session Conversion Rate | 14.43% |
| Return Records | 400,293 |
| Total Refund Amount | $43.29M |
| Customer Support Tickets | 66,938 |

### Customer Insights

- VIP customers represent approximately 6.97% of the customer base.
- VIP customers contribute approximately 56.85% of total customer lifetime spending.
- Repeat purchase rate across the available order history is approximately 50.92%.
- VIP and loyal customers contribute approximately 86.49% of delivered order value.

### Product Insights

- Electronics generates the highest category revenue.
- The highest-revenue product is SKU016346, generating approximately $210,788.
- SKU009527 generates the highest gross profit among the top ten products analyzed.
- SKU013599 has the highest gross margin among those top ten products.

### Returns Insights

- Apparel has the highest observed category return rate at approximately 7.64%.
- Beauty has the lowest observed category return rate at approximately 1.68%.

### Session Insights

- Mobile accounts for the largest number of sessions.
- Desktop has a slightly higher conversion rate than mobile and tablet.
- Conversion rates are very similar across devices and acquisition channels.

### Revenue Insights

- Delivered revenue increases substantially across the analyzed years.
- July has the highest aggregate monthly revenue across the available dataset.
- Average order value remains relatively stable across calendar months.

*Note: These findings describe the synthetic dataset and should not be interpreted as real-world e-commerce market statistics.*

## 7. Excel Dashboard

The project includes an Excel dashboard containing six KPI cards and six visualizations.

### Excel Dashboard Preview

![Excel Dashboard](images/dashboard_preview.png)

### Key Performance Indicators

- Total Orders
- Delivered Revenue
- Total Customers
- Average Order Value
- Session Conversion Rate
- Total Refunds

### Dashboard Visualizations

1. Monthly Revenue Trend
2. Customer Segment Distribution
3. Revenue by Product Category
4. Return Rate by Product Category
5. Session Conversion Rate by Device
6. Customer Support Ticket Status

**Dashboard workbook:** `Data/Processed/ecommerce_analysis.xlsx`

## 8. How to Run the Project

### Step 1: Clone the repository

```bash
git clone https://github.com/Ayush07-sys/synthetic-e-commerce-twin.git
```

### Step 2: Navigate to the project

```bash
cd synthetic-e-commerce-twin
```

### Step 3: Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### Step 4: Install the required libraries

```bash
pip install pandas duckdb pyarrow jupyterlab openpyxl
```

### Step 5: Download the dataset

Download the seven Parquet files from:

[Hugging Face – Free E-commerce Twin 14M](https://huggingface.co/datasets/HariJha/FreeEcommerceTwin14M)

Place them inside:

```text
Data/Raw/
```

### Step 6: Launch JupyterLab

```bash
jupyter lab
```

Open `notebooks/01_dataset_exploration.ipynb` and run the analysis.

## 9. License and Attribution

The dataset is licensed under **CC BY-NC 4.0**.

Dataset attribution:

**Free Synthetic E-commerce Twin 14M – HariJha**

[Hugging Face Dataset Repository](https://huggingface.co/datasets/HariJha/FreeEcommerceTwin14M)

This project uses the dataset for non-commercial educational and portfolio purposes. The dataset is synthetic and does not contain real customer or business information.

Please review the original dataset license before reusing or redistributing the data.

## 10. Author

**Ayush Kumar**

GitHub: [Ayush07-sys](https://github.com/Ayush07-sys)

---

*This project demonstrates an end-to-end data analytics workflow using Python, SQL, DuckDB, Jupyter Notebook and Microsoft Excel.*
