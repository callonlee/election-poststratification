# Data Sources

This analysis uses two datasets. One is publicly available. One is
restricted to licensed institutional access and cannot be included in
this repository.

---

## 1 — Canadian Election Study (CES) 2021 — Survey Data

**Status: Publicly available. Not included in this repo to avoid redundancy —
download directly from the source.**

The CES 2021 dataset is freely accessible to anyone. This project uses:

- **Campaign Period Survey (CPS):** demographic predictors (province, age,
  gender, education)
- **Post-Election Survey (PES):** vote choice outcome variable
  (`pes21_votechoice2021`)

### How to Access

**Option 1 — R package (recommended):**

```r
install.packages("cesR")
library(cesR)
get_ces("ces2021_web")
```

**Option 2 — Direct download:**

Visit the official CES website and download the 2021 dataset:
https://ces-eec.ca/

**Option 3 — Harvard Dataverse:**

https://doi.org/10.7910/DVN/XBZHKC

### Citation

Stephenson, L. B., Harell, A., Rubenson, D., & Loewen, P. J. (2022).
*2021 Canadian Election Study* [Data set]. Harvard Dataverse.
https://doi.org/10.7910/DVN/XBZHKC

### Variables Used

| Variable | Survey Wave | Description |
|---|---|---|
| `pes21_votechoice2021` | PES | Vote choice in 2021 federal election |
| `cps21_province` | CPS | Province of residence |
| `cps21_age` | CPS | Age in years |
| `cps21_genderid` | CPS | Gender identity |
| `cps21_education` | CPS | Highest level of education |

---

## 2 — Statistics Canada 2021 Census — Population Data

**Status: Restricted. Cannot be shared publicly.**

The 2021 Canadian Census Individual Public Use Microdata File (PUMF) was
accessed through the University of Toronto's institutional data license with
Statistics Canada. This data cannot be included in this repository due to the
terms of that data use agreement.

The census data is used exclusively to construct population counts $N_h$ for
each post-stratification cell. No individual-level census records appear in
any output of this analysis.

### How to Access

**Option 1 — Statistics Canada Research Data Centres (RDC):**

Researchers at Canadian universities can apply for access through the RDC
program. Applications are reviewed and access is granted for specific approved
research projects.

https://www.statcan.gc.ca/en/microdata/rdc

**Option 2 — University data library:**

Many Canadian universities have licensed access to Statistics Canada microdata
through their library systems. Check with your institution's data services or
research computing office.

**Option 3 — Statistics Canada Public Use Microdata Files:**

Statistics Canada makes certain Census Public Use Microdata Files available
directly. Check availability for the 2021 Census at:

https://www12.statcan.gc.ca/census-recensement/index-eng.cfm

### Citation

Statistics Canada. (2021). *Census of Canada, 2021: Individual public use
microdata file — Codebook*. Statistics Canada.

### Variables Used

| Variable | Description |
|---|---|
| `pr` | Province of residence (numeric code) |
| `agegrp` | Age group (numeric code, small bins) |
| `gender` | Gender (1 = Male, 2 = Female) |
| `hdgree` | Highest degree obtained (numeric code) |

### How the Census Data Is Processed

After loading, the four variables above are recoded into standardized
categorical groups matching the CES predictor categories exactly:

- **Province:** 10 provinces plus "Northern Canada" (Yukon, NWT, Nunavut combined)
- **Age group:** 18–29, 30–39, 40–49, 50–64, 65+
- **Gender:** Male, Female
- **Education:** Less than High School, High School Graduate, Some Post-secondary,
  Bachelor's Degree, Graduate Degree

Rows with missing values in any variable are removed. The cleaned dataset is
then collapsed to a cell-level count table: one row per unique combination of
the four variables, with a column `N` recording the number of Census respondents
in that cell.

This cell-level table (not individual Census records) is what feeds into the
post-stratification calculation.

---

## A Note on Reproducibility

Because the Census microdata cannot be shared, full end-to-end reproduction of
this analysis requires institutional data access. However:

- All data cleaning and recoding logic is fully documented in the analysis file
- The post-stratification methodology is self-contained and described in detail
  in Section 3 of the report
- The CES data is freely available and the modeling component can be run
  independently of the Census data
- Anyone with access to equivalent census population counts (by province, age,
  gender, and education) can substitute those counts and reproduce the
  post-stratification step