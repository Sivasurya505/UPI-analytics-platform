# UPI Analytics Platform – India's Digital Payments Intelligence Platform

## Problem Description

Public Unified Payments Interface (UPI) monthly statistics published by the National Payments Corporation of India (NPCI) are difficult to analyze directly in their raw form:

- **Fragmented and reverse-ordered files:** Monthly statistics for different financial years (FY 2024–25 and FY 2025–26) are published in separate Excel files and ordered from newest to oldest, making continuous multi-year trend analysis difficult.
- **Inconsistent raw formatting:** Transaction volumes and values are stored as comma-formatted text strings with whitespace artifacts (such as trailing tabs), and dates are stored as text labels (e.g., `March-2026`), preventing direct mathematical calculations.
- **Missing analytical metrics:** The raw tables only contain four base fields (`Month`, `No. of Banks live on UPI`, `Volume (In Mn.)`, and `Value (In Cr.)`) without month-over-month growth rates, average transaction value, financial-year comparisons, or anomaly flags.
- **Limited accessibility for non-technical users:** Business stakeholders lack a single interactive place to explore trends, inspect SQL/BI metrics, view baseline forecasts, and ask plain-English questions grounded in verified numbers.

---

## Proposed Solution

UPI Pulse is an end-to-end data analytics platform that transforms 24 months of raw NPCI UPI statistics (April 2024 – March 2026) into structured, decision-ready insights through an integrated workflow:

1. **Data Cleaning and Consolidation (Python):** Ingests and merges separate financial-year Excel datasets, removes comma and whitespace artifacts, converts text fields into numeric and datetime types, sorts records chronologically, and verifies zero duplicate rows or missing base metrics.
2. **Feature Engineering and Exploratory Analysis:** Computes month-over-month volume and value growth rates, weighted and monthly average transaction value (`₹`), financial-year comparisons (`FY 2024-25` vs. `FY 2025-26`), and growth correlations across 427.48 billion total transactions (₹574.80 lakh crore).
3. **Structured SQL Analytics (MySQL):** Stores the cleaned 24-month dataset in a constrained relational table (`upi_monthly_stats`) and runs 27 validation and analytical queries, including financial-year aggregations, top-month rankings, running totals, and window functions.
4. **Interactive BI Reporting (Excel & Power BI):** Provides an Excel workbook with 6 PivotTables and a Financial Year Slicer alongside a 4-page Power BI dashboard with 12 visuals and 4 DAX measures.
5. **Exploratory Forecasting and Anomaly Detection (Scikit-learn):** Uses a chronological 21-month train / 3-month test `LinearRegression` baseline to forecast volume and value, paired with IQR and 2-sigma statistical checks to flag unusual monthly growth movements.
6. **Web Application and Grounded AI Assistant (Streamlit & RAG):** Delivers all KPIs, interactive Plotly charts, 6-month exploratory forecasts, searchable CSV exports, and a ChromaDB + Google Gemini Q&A assistant injected with live Pandas-calculated dataset metrics to prevent hallucinated figures.

---

## Tech Stack

| Layer | Technologies Used |
|---|---|
| **Programming & Data Processing** | Python, Pandas, NumPy, OpenPyXL |
| **Database & Querying** | MySQL 8.0+ (DDL, Aggregations, Window Functions) |
| **Business Intelligence & Reporting** | Microsoft Excel (PivotTables, Slicers), Power BI, DAX |
| **Visualization** | Matplotlib, Plotly Express |
| **Machine Learning** | Scikit-learn (`LinearRegression`, MAE / RMSE / MAPE) |
| **Generative AI & RAG** | ChromaDB, Sentence Transformers (`all-MiniLM-L6-v2`), LangChain Text Splitters, Google Gemini (`google-genai`), `python-dotenv` |
| **Web Application** | Streamlit |
| **Version Control** | Git, GitHub |
