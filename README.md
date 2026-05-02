# Correcting Sampling Bias in Canadian Federal Election Forecasts: A Post-Stratification Approach

## Overview

Online political surveys are subject to systematic sampling bias — certain demographic
groups participate at higher rates than their true population share, causing raw survey
estimates to diverge from actual voter preferences. This project corrects for that bias
by applying logistic regression and post-stratification to the 2021 Canadian Election
Study (CES), using the 2021 Canadian Census as a population benchmark.

Five separate binary logistic regression models are fit — one per major federal party —
using province, age group, gender, and education level as predictors. The predicted
probabilities from each model are then applied to approximately 550 demographic cells
derived from the Census, and a population-weighted average produces bias-corrected vote
share estimates for each party.

## Key Finding

Post-stratification produced meaningful shifts in estimated vote share relative to the
raw CES proportions. The Conservative party estimate shifted upward after adjustment,
consistent with the overrepresentation of older, more Conservative-leaning respondents
in the online survey. The NDP estimate increased after adjustment, consistent with the
underrepresentation of younger, NDP-leaning respondents. These shifts are directionally
coherent with documented demographic alignments in Canadian federal politics.
The largest modeled shift was a 4.2 percentage point change between the raw CES
estimate and the post-stratified estimate.

## Methods

| Component | Detail |
|---|---|
| Survey data | 2021 Canadian Election Study (CES) — Post-Election Survey |
| Population data | Statistics Canada 2021 Census Individual PUMF |
| Model | Binary logistic regression (one model per party) |
| Predictors | Age group, gender, province, education level |
| Parties modeled | Liberal, Conservative, NDP, Bloc Québécois, Green |
| Post-stratification cells | Up to 550 (5 age × 2 gender × 11 region × 5 education) |
| Language | R (Quarto) |

## Repository Structure

```
election-poststratification/
├── README.md
├── analysis/
│   └── canadian_election_poststratification.qmd   — Full analysis file
├── data/
│   └── README_data.md                              — Data sources and access instructions
└── outputs/
    └── canadian_election_poststratification.pdf    — Rendered report
```

## How to Reproduce

1. Clone this repository

```bash
git clone https://github.com/callonlee/election-poststratification.git
cd election-poststratification
```

2. Obtain the CES 2021 dataset (publicly available)

```r
install.packages("cesR")
library(cesR)
get_ces("ces2021_web")
```

Or download directly from the [Canadian Election Study website](https://ces-eec.ca/).

3. Obtain the 2021 Canadian Census microdata through your institution's licensed access
or Statistics Canada's Research Data Centres program. See `data/README_data.md` for
full instructions.

4. Place both data files in your working directory and update the file paths in
`analysis/canadian_election_poststratification.qmd` (lines 66 and 95).

5. Render the analysis

```bash
quarto render analysis/canadian_election_poststratification.qmd
```

## Requirements

```r
install.packages(c("tidyverse", "knitr", "kableExtra"))
```

R version 4.0 or higher is recommended.

## Academic Context

Completed as part of STA304 — Surveys, Sampling and Observational Data  
University of Toronto, Fall 2025  
Instructor: Samantha-Jo Caetano

## References

Stephenson, L. B., Harell, A., Rubenson, D., & Loewen, P. J. (2022). *2021 Canadian
Election Study* [Data set]. Harvard Dataverse. https://doi.org/10.7910/DVN/XBZHKC

Statistics Canada. (2021). *Census of Canada, 2021: Individual public use microdata
file — Codebook*. Statistics Canada.

R Core Team. (2021). *R: A language and environment for statistical computing*.
R Foundation for Statistical Computing. https://www.R-project.org/
