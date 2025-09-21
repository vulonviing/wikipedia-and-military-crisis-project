# Wikipedia Attention & Financial Markets During Geopolitical Crises

This project investigates whether abnormal surges in public attention on **Wikipedia** can act as a leading indicator for financial market movements during **military and geopolitical crises**.

## Overview
- **Research Question**: Do Wikipedia pageview spikes on geopolitical and energy topics predict short-term movements in equities (S&P 500, NASDAQ) and commodities (Gold, Crude Oil)?
- **Key Findings**:  
  - Equities (S&P 500, NASDAQ) show **immediate negative reactions** (1–2 days).  
  - Commodities (Gold, Oil) show **delayed positive reactions** (Gold: ~8 days, Oil: ~13 days).  
- **Methodology**: Pearson correlation, lagged cross-correlation, and Granger causality tests on event windows.

## Data
- **Financial Data**: Yahoo Finance  
- **Wikipedia Data**: Wikimedia Pageview API  
- **Included Datasets**:  
  - `financial_data_full.csv`  
  - `financial_returns_full.csv`  
  - `thematic_indexes_full.csv`  
  - `wikipedia_data_full.csv`  

## Files
- `SMDA_Project_v11.ipynb` – Main Jupyter Notebook with analysis  
- `report.pdf` – Full academic-style report  
- CSVs – Pre-processed datasets  

## Insight
Wikipedia attention patterns during crises provide a **predictive signal** of market behavior, reflecting capital shifts from **risk-on equities** to **risk-off commodities**. This suggests potential use as an **early warning tool** for financial sentiment.
