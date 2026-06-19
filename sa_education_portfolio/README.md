# South African Post-Secondary Education: Data Science Portfolio Project

## Overview
A full end-to-end data science project analysing funding, access, equity, and outcomes in South Africa's post-school education and training (PSET) system (2018–2024).

## Data Sources
| Source | Description |
|--------|-------------|
| NSFAS Annual Report 2021/22 | Student financial aid beneficiaries and disbursements |
| Statistics on PSET 2021 (DHET) | Graduation rates, success rates, enrolment, staffing |
| 2022 Ministerial Statement on University Funding | Block grants, earmarked grants, subsidy allocations |
| Extended/Synthetic (clearly flagged) | Trend-estimated values for 2018–2019 and 2022 |

## Project Structure
```
sa_education_portfolio/
├── data/
│   ├── sa_education_master.csv       # Full extended dataset (original + synthetic)
│   └── sa_education_enriched.csv     # Output of notebook (with derived features)
├── notebooks/
│   └── SA_Education_Analysis.ipynb   # Main analysis notebook (10 sections)
├── outputs/
│   ├── fig1_nsfas.png                # NSFAS beneficiaries & disbursements
│   ├── fig2_per_student.png          # Per-student funding disparity
│   ├── fig3_equity.png               # Racial equity in success rates
│   ├── fig4_tvet.png                 # TVET completion & enrolment
│   ├── fig5_funding.png              # University funding allocation
│   ├── fig6_graduation.png           # Graduation rates by level
│   ├── fig7_correlation.png          # University metrics correlation
│   └── fig8_forecast.png             # NSFAS beneficiary forecast to 2026
└── README.md
```

## Analysis Sections
1. **Setup & Data Loading** — schema exploration, dtype handling
2. **Data Audit & Quality Check** — missing values, synthetic vs official flagging
3. **NSFAS Analysis** — beneficiary growth 2018–2022, stacked area chart, bar charts
4. **Equity Analysis** — success rate gaps by race & study mode, trend analysis
5. **TVET Sector** — completion rates, enrolment trends, programme benchmarking
6. **University Funding** — block/earmarked/NSFAS streams, teaching input units
7. **Graduation Rates** — by qualification level across years
8. **Key Findings** — synthesised statistical summary
9. **Predictive Modelling** — linear regression forecast of NSFAS beneficiaries to 2026
10. **Policy Recommendations** — 5 evidence-based recommendations

## Key Findings
- **NSFAS grew 26% (2018–2021)**: from 655,752 to 826,084 beneficiaries
- **2.7× per-student funding gap**: university students (R56,416) vs TVET (R20,879)
- **18.4pp equity gap**: African students in distance mode vs contact mode
- **N3 Engineering completion at 46.7%** — below 50% threshold
- **NSFAS recovery shortfall**: R83.8m below target (−19.7%) in 2021/22
- **Racial gap closing slowly**: ~0.3pp/year; convergence estimated ~2045 without intervention

## Tools & Libraries
- Python 3.10+
- pandas, numpy — data manipulation
- matplotlib, seaborn — visualisation
- scikit-learn — linear regression forecasting
- jupyter — notebook environment

## Data Transparency
All rows in the dataset include a `Source_File` column. Rows sourced from `Extended_Data_Synthetic` are trend-estimated or derived values, clearly noted in the `Notes` column. All official data is cited to page numbers in the respective reports.

## Skills Demonstrated
- Multi-source data integration and harmonisation
- Longitudinal trend analysis across 5+ years
- Equity and disparity quantification
- Time-series forecasting with statistical validation
- Policy-relevant data storytelling
- Clean, reproducible pipeline with documented data provenance
