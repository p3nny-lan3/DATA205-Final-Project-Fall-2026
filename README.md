# Occupational Wage Gaps Across Maryland

**Author:** Rin Hwang  
**Course:** DATA 205 Capstone in Data Science (Fall 2026)  
**Institution:** Montgomery College

---

## Project Overview

This project explores how occupational pay varies across Maryland using merged **2025 Maryland Occupational Employment and Wage Statistics (OEWS)** data and **Maryland Department of Planning** demographic records. By grouping Maryland's 23 counties and Baltimore City into the state's **13 official Local Workforce Development Areas (LWDAs)** and **22 major career sectors**, this analysis measures whether regional wage disparities stem from local industry mix or genuine geographic pay penalties within identical jobs.

## Interactive Tableau Map
Explore 2025 median wages and percentage pay gaps vs. the statewide baseline across all 24 Maryland jurisdictions and 13 LWDAs:
* **[View the Interactive Maryland Wage Gap Map on Tableau Public](https://public.tableau.com/app/profile/rin.hwang/viz/MarylandRegionalOccupationalWageGaps2025/MarylandMedianAnnualWageandRawPayGapbyLWDAin2025?publish=yes)**

---

## Key Findings

- **What You Do Matters Most:** Career sector accounts for **94.27%** of predictive importance in our Random Forest model and roughly **56%** of total log-wage variance in OLS fixed-effects regressions. High-skill fields like **Computer and Mathematical** (`$126,981` median) and **Management** (`$125,704` median) earn more than triple service sectors like **Food Preparation and Serving** (`$36,305` median).
  
- **A Consistent Rural Pay Penalty (`-8.26%`):** Even when comparing identical career sectors, rural regions (Western Maryland, Upper Shore, Lower Shore, and Southern Maryland) face a statistically significant **-8.26%** location pay penalty ($p = 4.72 \times 10^{-24}$). Roughly **27%** of the raw rural wage gap (`-11.36%`) comes from local industry mix, while **73%** reflects a pure geographic gap.
  
- **Regional Winners vs. Rural Lags (`+10.95%` to `-12.62%`):** Only **3 of the 13 LWDAs** beat the statewide detailed occupation median (`$63,690`), all in the Washington–Baltimore corridor: **Prince George's** (`$70,666` / `+10.95%`), **Montgomery** (`$69,871` / `+9.70%`), and **Baltimore City** (`$65,773` / `+3.27%`). Rural areas take the steepest hit, led by **Western Maryland** (`$55,652` / `-12.62%`), **Lower Shore** (`$56,046.50` / `-12.00%`), and **Upper Shore** (`$56,423` / `-11.41%`).
  
- **Knowledge-based Roles Swing Widely by Location:** Across 630 multi-region occupations, the exact same job pays a median of **$17,524.50 (+31.4%)** more in Maryland's highest-paying LWDA than its lowest-paying one. Knowledge-based fields average a **60.0%** regional spread (with **Legal** swinging **+116.9%**), while service roles like **Healthcare Support (+8.8%)** pay almost the same everywhere.

---
## Limitations
* **Unweighted Occupation Counts:** OEWS regional summaries weight every 6-digit occupation code equally rather than by total employment volume.

* **Small-Sample Suppression:** MD Labor suppresses wage/employment values for small employer samples, resulting in more reported detailed roles in urban hubs (e.g., 567 in Montgomery LWDA) than in smaller jurisdictions (e.g., 284 in Carroll LWDA).
  
* **Workplace vs. Residence:** OEWS measures wages where jobs are physically located rather than where residents live, so cross-county commuting is not captured.
---

## Repository Elements

```text
DATA205-Final-Project-Fall-2026/
├── 01-Data/
│   ├── raw/
│   └── processed/
├── Notebooks/
├── Docs/
└── Images/
├── .gitattributes        # Track raw Excel datasets via Git LFS since files are big
├── README.md
```

### 1. Root Configuration and Overview
- **`.gitattributes`**: Git Large File Storage (Git LFS) configuration file tracking raw Excel datasets (`*.xlsx`) so large binary data files resolve cleanly without bloating standard Git history.
  
- **`README.md`**: Main repository landing page summarizing project goals, key statistical findings, repository structure, and reproduction steps.

### 2. `01-Data/` (Raw & Processed Datasets)
- **`01-Data/raw/`**: Original unmodified source spreadsheets stored via Git LFS:
  - `2025_Maryland_OEWS.xlsx`: 2025 annual employment and wage distributions from the Maryland Department of Labor (`All Areas` tab).
  - `Maryland_Regional_Demographics.xlsx`: 2025 county-level population and racial/ethnic composition projections from the Maryland Department of Planning (`Regional_Share` tab).
- **`01-Data/processed/`**: Clean, analysis-ready CSV tables generated sequentially by the ingestion and modeling notebooks:
  - `MD_OEWS_Cleaned.csv`: Standardized annual wage dataset with occupation hierarchy flags (`is_total`, `is_major_group`, `is_detailed`).
  - `MD_LWDA_Demographics_Summary.csv`: County demographics aggregated into Maryland's 13 LWDAs with engineered `minority_pct`.
  - `MD_Wage_Demographics_Merged.csv`: Master modeling dataset joining all 14 geographic areas (13 LWDAs + Statewide) with `log_median_wage`, `sector_name`, and `is_rural`.
  - `MD_LWDA_Tableau_Summary.csv`: Region-level summary metrics (raw median wages, dollar gaps, and percentage gaps vs. statewide median) for Tableau.
  - `MD_Tableau_LWDA_Map.csv`: County-to-LWDA crosswalk mapping all 24 Maryland jurisdictions for choropleth mapping in Tableau.

### 3. `Notebooks/` (Code & Analysis Pipeline)
- **`01_Ingestion.ipynb`**: Fetches raw Git LFS spreadsheets directly into memory, standardizes headers, isolates detailed 6-digit occupations, maps counties to LWDAs, and exports cleaned CSVs.
- **`03_Exploratory_Data_Analysis.ipynb`**: Computes baseline descriptive statistics, normalizes wage skewness via natural log transformation (`3.62` to `0.64`), analyzes regional/sectoral spreads, and generates exploratory figures.
- **`04_Statistical_Modeling.ipynb`**: Executes hypothesis tests (paired *t*-test, Welch's *t*-test, one-way ANOVA, Chi-Square), VIF multicollinearity checks, OLS fixed-effects regressions (`HC3` robust standard errors), machine learning model comparisons (Ridge, OLS, Gradient Boosting, Decision Tree, Random Forest), residual diagnostics, and Tableau exports.

### 4. `Docs/` (Written Reports & Supporting Documentation)
- **`Final_Report.pdf`**: Complete capstone written report covering introduction, data sources, cleaning methodology, descriptive statistics, econometric/ML results, visualizations, and policy implications.
- **`Ingestion_Documentation.pdf`**: Technical documentation detailing raw data ingestion, cleaning rules, and feature engineering steps.
- **`EDA_Documentation.pdf`**: Summary of exploratory research questions, regional/sectoral findings, and dataset limitations.
- **`Statistical_Modeling_Documentation.pdf`**: Full documentation of hypothesis test outputs, VIF checks, nested OLS specifications, and machine learning model comparisons.
- **`Sources.pdf`**: Data dictionary and source documentation covering dataset publishers, download links, included/excluded records, variable definitions, and data suppression caveats.
- **`References.pdf`**: Citations and links for regional/occupational frameworks (Rural Maryland Council, MD Labor LWDAs, BLS SOC system), statistical methods, and Python/Tableau software documentation.

### 5. `Images/` (Saved Visualizations)
- Contains high-resolution PNG figures exported from the notebooks for the final report and presentation (including `rf_feature_importance_pillars.png`, wage skewness distributions, sector comparisons, and OLS residual diagnostic plots).

--- 

## How to Reproduce
1. Clone this repository (`git lfs pull` if running locally, or run directly in Google Colab via the raw Git LFS URLs built into the notebooks).
   
3. Run **`01_Ingestion.ipynb`** to clean the 2025 OEWS and demographic files and output `MD_Wage_Demographics_Merged.csv`.
   
5. Run **`03_Exploratory_Data_Analysis.ipynb`** to reproduce summary statistics, skewness checks, and sector/regional charts.
   
7. Run **`04_Statistical_Modeling.ipynb`** to execute the hypothesis tests, VIF checks, OLS fixed-effects models, Random Forest benchmarks, and Tableau crosswalk exports (`MD_LWDA_Tableau_Summary.csv` and `MD_Tableau_LWDA_Map.csv`).

---

## Data Sources and Tech Tools 

- **Data Sources:**
  - Maryland Department of Labor — *2025 Occupational Employment and Wage Statistics (OEWS), All Areas*
  - Maryland Department of Planning — *2025 Regional Population and Racial/Ethnic Share Projections* (U.S. Census Bureau)
    
- **Tools and Libraries:** Python (`pandas`, `numpy`, `scipy`, `statsmodels`, `scikit-learn`, `matplotlib`, `seaborn`), Google Colab, Tableau, and GitHub (with Git LFS for raw `.xlsx` files).

--- 
## Author and Acknowledgements
- **Author:** Rin Hwang — [GitHub (`@p3nny-lan3`)](https://github.com/p3nny-lan3)
  
- **Acknowledgements:** Thank you to Professor Mais Alraee, Professor Rebin Muhammed, Professor Hossein Zare, Professor Maisha Maliha, and the entire Data Science Department. I would also like to thank my DATA 2025 classmates for their support and feedback throughout the semester.
