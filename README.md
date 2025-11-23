# Siddarth_Associates
Data cleanup ,total and visualization reports in power BI 

International Trade Data Analysis & Pipeline

1. Project Summary
   
Goal: Replace manual Excel workflows with a repeatable, documented data pipeline (Python → SQL → Power BI/Tableau) that cleans, enriches, stores, and visualizes international trade shipment data (2017–2025).

Deliverables:

•	Cleaned dataset CSV and SQLite DB

•	Python scripts / Jupyter notebooks for parsing, cleaning, feature engineering

•	SQL queries for aggregation & analysis

•	Power BI (.pbix) or Tableau (.twb) dashboard or PDF export

•	This document (requirements, plan, code snippets, queries, dashboard blueprint)
________________________________________

2. Data (Input Schema)
   
Key columns expected in the raw file (example names):

•	Date of Shipment (DD/MM/YYYY)

•	HSN Code

•	Goods Description (unstructured text)

•	Quantity

•	Unit
•	Unit Price (INR)
•	Total Value (INR)
•	Duty Paid (INR)
•	Supplier Name and Address
•	HSN Description

Important: Goods Description is free-form (brand, model, specs and sometimes embedded quantity/price). Parsing requires regex/NLP.

________________________________________ 

3. Proposed Pipeline (High level)
   
1.	Ingest (Python)
   
o	Read raw file(s) (pandas.read_csv, dtype=str, low_memory=False).

3.	Parsing & Cleaning (Python)
o	Standardize column names, trim whitespace, lowercase where useful.

o	Parse Goods Description using ordered regex patterns + fallback NLP heuristics.

o	Standardize Unit values and coerce numeric fields.

o	Convert date fields to datetime and create year, month, quarter.

o	Compute Grand Total = Total Value (INR) + Duty Paid (INR).

5.	Enrichment & Feature Engineering
   
o	Extract: model_name, model_number, capacity, material, embedded_quantity, unit_price_usd (if present).

o	Map HSN Code → Category and Sub-Category using a ruleset file (CSV or JSON).

7.	Persist
o	Save cleaned CSV: data/processed/trade_cleaned.csv.
o	Load to DB: SQLite trade.db (table shipments) using SQLAlchemy.
8.	Analysis
o	Run SQL queries for YoY growth, Pareto HSN, supplier longevity, model-level economics.
9.	Visualize
o	Power BI / Tableau dashboards (macro + micro views).

________________________________________

4. Python Implementation (Files & Functions)
   
Suggested repo layout
project/
  data/raw/
  data/processed/
  notebooks/
  src/
    cleaning/
      clean_base.py        # core functions: load_raw, convert_dates, coerce_numeric, canonicalize_units
      parse_description.py # functions to parse Goods Description
    db/
      load_to_db.py        # writes to SQLite / other DB
  docs/
  reports/
  
Key functions (short signatures)

def load_raw(path: Path) -> pd.DataFrame

def basic_inspect(df: pd.DataFrame) -> None

def parse_goods_description(df: pd.DataFrame, col: str='GoodsDescription') -> pd.DataFrame

def convert_dates(df: pd.DataFrame, col: str=None) -> pd.DataFrame

def coerce_numeric(df: pd.DataFrame, cols: list) -> pd.DataFrame

def canonicalize_units(df: pd.DataFrame, unit_col: str='Unit') -> pd.DataFrame

def engineer_features(df: pd.DataFrame) -> pd.DataFrame  # compute Grand Total, categories etc.

Parsing approach (recommended)

1.	Preprocessing: normalize whitespace, remove weird unicode, replace multiple separators with single space.
   
3.	Ordered regex patterns (most specific → least):
4.	
o	Model & model number: r"(?P<brand>[A-Z][a-zA-Z0-9]+)\s+(?:ITEM\s+)?MODEL\s+(?P<model>\w{2,})" (example pattern)
o	Capacity: r"(\d+\.?\d+)\s*(ml|l|kg|g|ct|mm|cm|kW|W)"

o	Embedded quantity: patterns like r"(?P<qty>\d+)\s*(pcs|nos|ctn|kg)"
o	Unit price USD: r"\$\s*(?P<price>\d+[\.,]?\d*)" or (?P<price>\d+[\.,]?\d*)\s*USD

6.	Fallback NLP:
o	Tokenize, POS-tag (spaCy) and use NER for model-like tokens if regex fails.

8.	Validation: If parsed embedded_quantity conflicts with Quantity column, keep both and flag rows.
________________________________________
5. SQL: Suggested Tables & Indexes
   
Table shipments (columns):

•	id (autoinc), date_of_shipment (date), year, month, quarter

•	hsn_code, hsn_description, category, sub_category

•	model_name, model_number, capacity, material

•	quantity, unit, unit_standardized, embedded_quantity
•	unit_price_inr, total_value_inr, duty_paid_inr, grand_total_inr

•	supplier_name, supplier_address, port

Indexes: CREATE INDEX idx_ship_year ON shipments(year); CREATE INDEX idx_hsn ON shipments(hsn_code);

________________________________________

6. Important SQL Queries (ready-to-run)
   
6.1 YoY Growth (%):
-- YoY growth for a metric (Total Value)

WITH yearly AS (
  SELECT year, SUM(total_value_inr) AS total_value
  FROM shipments
  GROUP BY year
)

SELECT
  y.year,
  y.total_value,
  (y.total_value - LAG(y.total_value) OVER (ORDER BY y.year)) / NULLIF(LAG(y.total_value) OVER (ORDER BY y.year),0) AS yoy_pct
FROM yearly y
ORDER BY y.year;

6.2 Pareto Top 25 HSN by Value + Others bucket:

WITH hsn_vals AS (
  SELECT hsn_code, SUM(total_value_inr) AS val
  FROM shipments
  GROUP BY hsn_code
  
), ranked AS (
  SELECT hsn_code, val, RANK() OVER (ORDER BY val DESC) AS rnk
  
  FROM hsn_vals
), total AS (SELECT SUM(val) AS total_val FROM hsn_vals)

SELECT

  CASE WHEN rnk <= 25 THEN hsn_code ELSE 'OTHERS' END AS hsn_group,
  SUM(val) AS group_val,
  SUM(val) * 100.0 / (SELECT total_val FROM total) AS pct_of_total
FROM ranked

GROUP BY hsn_group

ORDER BY group_val DESC;
6.3 Supplier longevity (active in 2025 vs historical):

SELECT supplier_name,

  MAX(year) AS last_year_active,
  MIN(year) AS first_year_active,
  COUNT(DISTINCT year) AS active_years
  
FROM shipments
GROUP BY supplier_name
HAVING MAX(year) = 2025;

________________________________________

7. Analysis & Visuals (Power BI / Tableau) — Dashboard Blueprint
   
Macro Dashboard (single-page)
•	Header: KPI cards — Total Value (latest year), YoY % change, Total Duty, Number of Suppliers

•	Top-left: Line chart — Year on X, Sum(Grand Total) on Y (Series: Total Value, Duty Paid)

•	Top-right: Heatmap / Matrix — YoY % by metric & year

•	Bottom-left: TreeMap or Sunburst — Category → Sub-Category (size = Value)

•	Bottom-right: Pareto bar chart — Top 25 HSN by Value (others aggregated)

•	Slicers: Year, Country, Supplier, Category

Micro Dashboard

•	Model-level table (searchable) with columns: Model Name, Supplier, Year, Quantity, Unit Price, Grand Total

•	Scatter: Unit Price vs Quantity (bubble size = Value) per model

•	Supplier comparison panel: Top suppliers and their unit price distributions (boxplot/histogram)
________________________________________

8. Example Python snippets
   
Grand Total feature

df['total_value_inr'] = pd.to_numeric(df['Total Value (INR)'], errors='coerce')

df['duty_paid_inr'] = pd.to_numeric(df['Duty Paid (INR)'], errors='coerce')

df['grand_total_inr'] = df['total_value_inr'].fillna(0) + df['duty_paid_inr'].fillna(0)
Category mapping (simple rules file)
# categories.json example: {"85": "Electronics", "90": "Optical"}

import json

cats = json.load(open('config/categories.json'))
# map by HSN prefix
df['hsn_prefix'] = df['HSN Code'].astype(str).str[:2]

df['category'] = df['hsn_prefix'].map(cats).fillna('Other')
Parsing regex example
import re
pattern = re.compile(r"(?P<brand>[A-Z][a-zA-Z]+)\s+ITEM\s+MODEL\s+(?P<model>\w+)")
def parse_desc(text):
    m = pattern.search(text or '')
    if m:
        return m.groupdict()
    return {}
________________________________________

9. Deliverables Checklist (what to submit)
    
•	notebooks/ or src/ with parsing & cleaning code (well-commented)

•	data/processed/trade_cleaned.csv (cleaned sample)

•	data/processed/trade.db (SQLite) or exported SQL dump

•	sql/queries.sql containing the queries above and others

•	reports/dashboard.pbix or reports/dashboard.pdf

•	This document (planning + instructions)
________________________________________
10. Suggested Timeline (for a student assignment)
    
•	Day 1–2: Data inspection & parsing rules

•	Day 3–4: Implement parsing, unit standardization, date & numeric coercion
•	Day 5: Feature engineering & category rules

•	Day 6: Load to DB & write SQL queries

•	Day 7: Build Power BI dashboard & prepare final report
________________________________________

11. Notes & Assumptions
    
•	All monetary fields assumed INR can be coerced to numeric (non-standard formats cleaned in pre-processing).

•	HSN→Category mapping is rule-based and may need human verification.

•	Goods Description parsing will not be 100% accurate; flag uncertain rows for manual review. 

Raw data    







<img width="644" height="511" alt="image" src="https://github.com/user-attachments/assets/ae9b8ed0-0ca0-4142-9a55-8881a364f94f" />









Final data  



<img width="688" height="529" alt="image" src="https://github.com/user-attachments/assets/59243ac9-51ba-46c8-baf2-69e8a4ef9325" /> 






________________________________________


Power BI    








<img width="728" height="529" alt="image" src="https://github.com/user-attachments/assets/c2308a9f-cdeb-40f9-a6a3-d565fd97c2f3" /> 








<img width="728" height="529" alt="image" src="https://github.com/user-attachments/assets/50da9084-c9fe-41b8-bcfa-05b57fba1f9c" />




 

