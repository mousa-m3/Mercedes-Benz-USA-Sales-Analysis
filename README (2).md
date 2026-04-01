# 🚗 Mercedes-Benz USA — Power BI Data Analysis

## Overview

This project is a **Power BI data analysis** of Mercedes-Benz used car listings in the United States. It explores pricing trends, mileage patterns, model popularity, customer ratings, and year-over-year inventory distribution across 2,429 vehicle listings.

---

## Project Files

| File | Description |
|---|---|
| `mercedes.pbix` | Power BI report file — open with Power BI Desktop |
| `usa_mercedes_benz_prices.csv` | Raw dataset used as the data source |
| `README.md` | Project documentation |
| `metadata.json` | Machine-readable dataset schema and statistics |

---

## Dataset Summary

| Property | Value |
|---|---|
| **Total Listings** | 2,429 vehicles |
| **Year Range** | 2014 — 2024 |
| **Price Range** | $8,999 — $229,918 |
| **Average Price** | $55,994 |
| **Mileage Range** | 100 — 194,043 mi |
| **Average Mileage** | 20,075 mi |
| **Average Rating** | 4.53 / 5.0 |
| **Unique Model Series** | 15+ |

---

## Key Insights

### 💰 Pricing
- Average listing price is **$55,994**
- 50% of listings fall between **$38,000 and $62,440**
- The most expensive listing reaches **$229,918**
- Only **1 listing** had no price available

### 🏎️ Most Listed Models
| Model | Listings |
|---|---|
| AMG | 388 |
| C-Class | 286 |
| GLE | 275 |
| GLB | 238 |
| GLC | 231 |
| E-Class | 184 |
| GLA | 151 |
| CLA | 142 |
| GLS | 111 |
| EQB | 101 |

### 📅 Listings by Year
- **2023** dominates with **925 listings** (38% of total)
- **2021** and **2020** are the next most common model years
- Older models (pre-2018) are rare in the dataset

### ⭐ Ratings
- Average rating: **4.53 / 5.0**
- Ratings range from **2.1 to 5.0**
- 294 listings have no rating data

### 🛣️ Mileage
- Average mileage: **20,075 mi**
- 25% of listings have under **5,845 mi** — nearly new condition
- Highest mileage recorded: **194,043 mi**

---

## Power BI Report

Open `mercedes.pbix` using **Power BI Desktop** (free download from Microsoft).

The report covers:
- Price distribution across models and years
- Mileage vs. price relationship
- Top models by listing count
- Rating analysis by model series
- Year-over-year inventory trends
- Electric models (EQB, EQS, EQE) vs traditional combustion models

---

## How to Reproduce in Python

```python
import pandas as pd

df = pd.read_csv('usa_mercedes_benz_prices.csv')

# Clean price
df['price_clean'] = df['Price'].str.replace('[$,]', '', regex=True)
df['price_clean'] = pd.to_numeric(df['price_clean'], errors='coerce')

# Clean mileage
df['mileage_clean'] = df['Mileage'].str.replace(',', '').str.replace(' mi.', '').str.strip()
df['mileage_clean'] = pd.to_numeric(df['mileage_clean'], errors='coerce')

# Extract year
df['year'] = df['Name'].str.extract(r'(20\d{2}|19\d{2})')

print(df.describe())
```

---

## Tools Used

- **Power BI Desktop** — dashboard and visualizations
- **Python / Pandas** — data exploration and cleaning
- **CSV** — raw data source

---

## Data Source

Dataset sourced from **Kaggle** — USA Mercedes-Benz car listings scraped from online marketplaces.
