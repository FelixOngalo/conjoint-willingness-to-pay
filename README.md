# Conjoint Analysis and Willingness to Pay in R

## Question
Customers choose between product bundles of brand, battery life, warranty and price. How much is each feature worth in dollars, which matters most, how do young and older buyers differ, and what price maximises profit?

## Key findings
*(Fill in from your own run — see `reports/report.qmd`.)*

## What is in it
- Simulated choice-based conjoint survey (600 respondents x 8 tasks x 3 products plus a "none" option) with KNOWN part-worths and two price-sensitivity segments
- Messy raw export: label variants ("Brand A" / "brand a", "20 hours" / "20h", "$15" / "15"), duplicates, dropouts, straight-liners, with a cleaning log
- Multinomial logit written from scratch with an analytic gradient and `optim`
- Parameter recovery against the truth, with and without cleaning
- Willingness to pay and attribute importance with a respondent-level bootstrap
- Segment models and a likelihood-ratio test
- Market-share simulator: price sweep, profit-maximising price with bootstrap uncertainty, a new-competitor scenario and the IIA caveat

## Tools
R, dplyr, tibble, Quarto.

## Reproduce
```r
install.packages(c("dplyr", "tibble", "knitr"))
source("R/00_simulate_data.R"); source("R/01_clean_explore.R")
source("R/02_estimate_mnl.R"); source("R/03_market_simulator.R")
# then render reports/report.qmd
```

## Project structure
```
R/            functions and numbered scripts 00-03
data/raw/     simulated choice tasks and respondent list
data/clean/   cleaned data and results (.rds)
reports/      report.qmd
```

## Limitations
Simulated, perfectly logit-consistent respondents; linear price effect inside the tested range; IIA assumption in the simulator.
