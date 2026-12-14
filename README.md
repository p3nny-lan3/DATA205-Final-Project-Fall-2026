# Occupational Wage Gaps Across Maryland

**Author:** Rin Hwang  
**Course:** DATA 205 Capstone in Data Science (Fall 2026)  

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
## Repository Structure

```text
├── 01-Data/
│   ├── raw/                  # 2025_Maryland_OEWS.xlsx & Maryland_Regional_Demographics.xlsx (Git LFS)
│   └── processed/            # Cleaned OEWS, demographic summaries, merged dataset, & Tableau CSVs
├── Notebooks/                # Sequential Jupyter/Colab analysis notebooks
│   ├── 01_Ingestion.ipynb
│   ├── 03_Exploratory_Data_Analysis.ipynb
│   └── 04_Statistical_Modeling.ipynb
├── Docs/                     # Project documentation (Ingestion, EDA, Statistical Modeling, Final Report)
└── Images/                   # Saved high-resolution visualizations & residual diagnostic plots
```

---

## Data Sources and Tech Tools 

- **Data Sources:**
  - Maryland Department of Labor — *2025 Occupational Employment and Wage Statistics (OEWS), All Areas*
  - Maryland Department of Planning — *2025 Regional Population and Racial/Ethnic Share Projections* (U.S. Census Bureau)
    
- **Tools and Libraries:** Python (`pandas`, `numpy`, `scipy`, `statsmodels`, `scikit-learn`, `matplotlib`, `seaborn`), Google Colab, Tableau, and GitHub (with Git LFS for raw `.xlsx` files).
