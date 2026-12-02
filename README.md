# From Raw Data to Business Intelligence with Spark

An end-to-end pipeline for a UK online gift retailer (**UCI Online Retail**, 541,909 transaction lines, Dec 2010 to Dec 2011). It covers ingestion with a data-quality gate, a Bronze / Silver / Gold lakehouse in PySpark, business marts in Spark SQL, charts, and an interactive dashboard for the sales director.

Notebook: [`Assignment3_RawDataToBI.ipynb`](Assignment3_RawDataToBI.ipynb)

```
raw CSV ─► BRONZE + QUARANTINE ─► SILVER ───────────────────────► GOLD (Spark SQL) ─────────────► BI
541,909    typed, quality gate    de-duplicated, business rules,   monthly KPIs, countries,          matplotlib charts,
lines                             returns split out, partitioned   products / Pareto, RFM segments,  Plotly dashboard,
                                  by month, full reconciliation    order heatmap, returns            CSV export for Power BI
```

## Key figures

| Metric | Value |
|---|---|
| Product revenue | £10.25 M |
| Orders / customers | 19,773 / 4,334 |
| Average order value | £518 |
| Return rate | 4.6 % |
| Products making 80 % of revenue | 824 of 3,900 |
| Average month-1 cohort retention | 20.4 % |

**Data quality reconciliation:** every raw record ends in exactly one place. 5,268 duplicates were removed, 2,989 non-product codes and 2,480 zero or negative prices were rejected (each with a reason), 8,668 lines are returns and 522,504 are sales.

**Extras:** monthly cohort retention in Spark SQL, and MLlib KMeans clustering on log-RFM compared with the rule-based segments.

## Outputs

- [`assignment3_outputs/dashboard.html`](assignment3_outputs/dashboard.html): a single-page interactive dashboard that works offline. Download it and open it in a browser.
- [`assignment3_outputs/map_revenue_by_country.html`](assignment3_outputs/map_revenue_by_country.html): a choropleth of revenue by country.
- [`assignment3_outputs/bi_export/`](assignment3_outputs/bi_export/): the Gold marts as CSV, ready for Power BI or Excel.
- `metrics.json`, `dq_report.json`: the measured results and the quality report.

The Bronze, Silver and Gold Parquet tables are not committed. The notebook rebuilds them.

## How to run

Requirements: Java 17+, Python 3.10+, then:

```bash
pip install "pyspark>=3.4" pandas pyarrow matplotlib plotly
```

Run the notebook from top to bottom. It downloads the raw CSV (45 MB) into `data/retail/` on the first run. On Windows, Spark needs `HADOOP_HOME` with `winutils.exe`.

## Team

Jamila Ouzzane · Ayoub Moutik · Omar Elkhali (Advanced Big Data course)

## Data

Online Retail dataset, Daqing Chen, UCI Machine Learning Repository (CC BY 4.0).
