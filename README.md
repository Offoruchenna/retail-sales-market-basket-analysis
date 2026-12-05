Retail-sales-market-basket-analysis
12-Month Retail Sales & Market Basket Analysis (Python)

## Overview
An end-to-end exploratory data analysis (EDA) and market basket workflow in **Python (Google Colab)** using 12 monthly retail sales datasets (`Sales_January_2019.csv` through `Sales_December_2019.csv`)[cite: 1]. The notebook consolidates raw monthly exports, audits and cleans records, engineers geographic and time-based features, and uncovers seasonality, top-performing cities, peak ordering hours, and frequently co-purchased products[cite: 1].

## Dataset & Workflow Summary
* **Data Ingestion & Consolidation:** Loaded and concatenated 12 monthly CSV files into a unified dataset (`186,850` raw rows across `7` columns, including `source_file`)[cite: 1].
* **Data Cleaning & Type Casting:** Removed missing (`NaN`) rows (`186,305` valid rows retained) and cast `Quantity Ordered` (`Int64`) and `Price Each` (`float64`) to proper numeric types[cite: 1].
* **Feature Engineering:** Extracted `city` from `Purchase Address`, parsed `Order Date` into datetime objects, calculated line-item `Sales` (`Quantity Ordered * Price Each`), and derived `Month`, `Month_Name`, and `Hour`[cite: 1].
* **Visualizations & Co-Purchase Analysis:** Aggregated sales across months, cities, and hours; computed product pair frequencies across multi-item orders using `Counter` and `itertools.combinations`; and generated bar charts with linear trendlines using `matplotlib`[cite: 1].

## Key Findings
* **Seasonality & Top Months:** **December** led all months in total revenue (`$4,613,443.34` across `24,004` unique orders and `28,114` units), followed by **October** (`$3,736,726.88`) and **April** (`$3,390,670.24`), while **January** recorded the lowest monthly sales (`$1,822,256.73`)[cite: 1].
* **Top Purchasing Cities:** **San Francisco** generated the highest sales (`$8,262,203.91` from `42,898` unique orders), ahead of **Los Angeles** (`$5,452,570.80`) and **New York City** (`$4,664,317.43`)[cite: 1].
* **Peak Ordering Hours:** Order volume peaked in the **evening around 19:00 (7 PM)** with `12,905` order rows (`12,377` unique orders; `$2,412,938.54`), alongside strong midday/lunchtime activity at **12:00** (`12,587` rows) and **11:00** (`12,411` rows)[cite: 1].
* **Top Co-Purchased Product Pairs:** Among multi-item orders, flagship phones paired most frequently with their matching charging cables and headphones:
  1. **iPhone + Lightning Charging Cable** (`1,011` times)[cite: 1]
  2. **Google Phone + USB-C Charging Cable** (`997` times)[cite: 1]
  3. **iPhone + Wired Headphones** (`462` times)[cite: 1]
  4. **Google Phone + Wired Headphones** (`422` times)[cite: 1]
  5. **iPhone + Apple Airpods Headphones** (`373` times)[cite: 1]

## Tools & Libraries
* **Environment:** Google Colab (Python 3)[cite: 1]
* **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `glob`, `os`, `collections.Counter`, `itertools.combinations`[cite: 1]

## Repository Contents
* `*.ipynb` — Complete Google Colab analysis notebook with code and outputs[cite: 1]
* `README.md` — Project documentation and summary of findings
