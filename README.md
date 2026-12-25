# Regional Monetary Transmission

A comparative econometric study of Indian property valuations across regional markets[span_3](start_span)[span_3](end_span).

## Research Overview
This repository is an independent economics research project that analyzes monetary transmission across different regional economies in India[span_4](start_span)[span_4](end_span). It examines the uneven impact of policy interest rates on the House Price Index (HPI) of two structurally distinct urban markets[span_5](start_span)[span_5](end_span):
* **Bengaluru:** A tech-driven hub[span_6](start_span)[span_6](end_span).
* **Ahmedabad:** A market driven primarily by trade and manufacturing[span_7](start_span)[span_7](end_span).

## Data Infrastructure and Pipeline
The project is built in Python 3 using data sourced directly from official repositories to ensure data integrity and academic reproducibility[span_8](start_span)[span_8](end_span). The custom data pipeline uses the following libraries[span_9](start_span)[span_9](end_span):
* `pandas` — Asymmetric timeline matching and synchronization[span_10](start_span)[span_10](end_span).
* `re` (regular expressions) — Cleaning irregular text strings from central bank datasheets[span_11](start_span)[span_11](end_span).
* `statsmodels` — Running the core Ordinary Least Squares (OLS) regression[span_12](start_span)[span_12](end_span)[span_13](start_span)[span_13](end_span).
* `matplotlib` — Plotting comparative HPI vs. Repo rate trends[span_14](start_span)[span_14](end_span).

## Empirical Analysis Results
The quantitative pipeline shows a clear divergence in how interest rate adjustments affect localized real estate markets[span_15](start_span)[span_15](end_span):

| Regional Market Indicator | Evaluated $R^2$ | Observed Transmission Response |
| :--- | :---: | :--- |
| **Bengaluru** (tech-hub)[span_16](start_span)[span_16](end_span) | `0.1197`[span_17](start_span)[span_17](end_span) | High sensitivity: heavily driven by formal mortgage credit cycles[span_18](start_span)[span_18](end_span). |
| **Ahmedabad** (industrial hub)[span_19](start_span)[span_19](end_span) | `0.0703`[span_20](start_span)[span_20](end_span) | Low sensitivity: insulated by traditional cash equity structures[span_21](start_span)[span_21](end_span). |

## Repository Contents
* `README.md` — Overview of the research project[span_22](start_span)[span_22](end_span).
* `housing_analysis.py` — Core Python script for data cleaning, regression, and visualization[span_23](start_span)[span_23](end_span).
* `Housing_analysis_report` — Research report detailing the methodology and results *(add `.pdf`/`.docx` extension here)*[span_24](start_span)[span_24](end_span).
* `all_india_hpi.xlsx` — All-India House Price Index dataset[span_25](start_span)[span_25](end_span).
* `INTDSRINM193N.csv` — Central bank discount lending rates dataset[span_26](start_span)[span_26](end_span).
