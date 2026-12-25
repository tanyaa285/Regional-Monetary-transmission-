# Regional-Monetary-transmission-
A comparative econometric study of Indian property valuations across regional Indian markets.
## Research overview 
This repository is an independent economics research project which analyzes the monetary transmission across different economies in India. It represents the uneven impact of policy interest rates over the House price index of two distinct regional economic markets in India. The divergence observed is due to the alternations in the structural composition of both the economies.
Bengaluru, is a tech-driven hub, while on the other hand, Ahmedabad relies primarily on trade and manufacturing.
## Data infrastructure and pipeline
The project has been created using python 3. It features the data sourced directly from the official repositories in order to ensure data integrity and academic reproductiblity.
The custom data pipeline was built with the help of following python 3 libraries:
pandas- for asymmetric timeline matching and synchronisation.
re (regular expressions)- for cleaning irregular text strings from central bank datasheets.
statsmodels- for running the core Ordinary Least squares (OLS) regression.
matplotlib- used for plotting comparative HPI vs Repo rate trends.
## Empirical analysis results 
The quantitative pipeline calculated a clear divergence in how interest rate adjustments impact localised real estate markets-
______________________________________________
Regional market | Evaluated | Observed trans-
   indicator    |     R²    | mission response 
________________|___________|__________________
Bengaluru metric| 0.1197    | High sensitivity:
(tech-hub)      |           | heavily driven by 
                |           | formal mortgage 
		|	    |   credit cycle.
———————————————————————————————————————————————
Ahmedabad metric|  0.0703.  | Low sensitivity:
(industrial hub)|           | insulated by 
                |           | traditional cash
		|           | equity structures.
———————————————————————————————————————————————
## Contents
README.md - An overview of the research project.
housing_analysis.py - The python code written for the project.
Housing_analysis_report - A research report written regarding the methodology and result of the project.
all_india_hpi.xlsx - The all India house price index file.
INTDSRINM193N.csv - The central bank discount lending rates data.
