# Regional Monetary Transmission

A comparative econometric study of Indian property valuations across regional markets.

## Research Overview
This repository is an independent economics research project that analyzes monetary transmission across different regional economies in India. It examines the uneven impact of policy interest rates on the House Price Index (HPI) of two structurally distinct urban markets:
* **Bengaluru:** A tech-driven hub.
* **Ahmedabad:** A market driven primarily by trade and manufacturing.

## Data Infrastructure and Pipeline
The project is built in Python 3 using data sourced directly from official repositories to ensure data integrity and academic reproducibility. The custom data pipeline uses the following libraries:
* `pandas` — Asymmetric timeline matching and synchronization.
* `re` (regular expressions) — Cleaning irregular text strings from central bank datasheets.
* `statsmodels` — Running the core Ordinary Least Squares (OLS) regression.
* `matplotlib` — Plotting comparative HPI vs. Repo rate trends.

## Empirical Analysis Results
The quantitative pipeline shows a clear divergence in how interest rate adjustments affect localized real estate markets:

| Regional Market Indicator | Evaluated $R^2$ | Observed Transmission Response |
| :--- | :---: | :--- |
| **Bengaluru** (tech-hub) | `0.1197` | High sensitivity: heavily driven by formal mortgage credit cycles. |
| **Ahmedabad** (industrial hub) | `0.0703` | Low sensitivity: insulated by traditional cash equity structures. |

## Limitations and Future Work

Because this model only looks at the direct relationship between policy interest rates and HPI, the relatively low $R^2$ values (`0.1197` and `0.0703`) are expected—interest rates are just one of many factors driving property prices. Some next steps I'd like to test:

* **Lags:** Checking whether rate changes take a few quarters to fully show up in housing prices.
* **Other variables:** Adding controls like local income growth, inflation, or housing supply to get a fuller picture.
* **Time-series checks:** Testing for stationarity and using Newey-West standard errors to account for autocorrelation.

## Repository Contents
* `README.md` — Overview of the research project.
* `Housing_econometrics.py` — Core Python script for data cleaning, regression, and visualization.
* `Housing_analysis_report.pdf` — Research report detailing the methodology and results *
* `all_india_hpi_data.xlsx` — All-India House Price Index dataset.
* `INTDSRINM193N.csv` — Central bank discount lending rates dataset.
