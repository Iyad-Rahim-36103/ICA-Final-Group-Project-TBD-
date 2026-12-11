# ICA-Final-Group-Project-101446-7 
Team: 101446-7 Muhammad Wasay 36098, Iyad Rahim 36103, Aiza Adil Kushtiwala 37270, Kazi Abdul Majeed 37175
# Student Data Analytics Project Kit: Pakistan's Persistent Trade Deficit
**Project Title:** Pakistan's Persistent Trade Deficit  
**Research Question:** What are the structural drivers behind Pakistan's persistent trade deficit over the last decade (2015–2025)?  
**Team ID:** 101446-7
**Team Members:**
- Muhammad Wasay (36098) — Coordinator
- Iyad Rahim (36103) — Data Lead
- Kazi Abdul Majeed Abid (37175) — Analysis Lead
- Aiza Adil Kushtiwala (37270) — Documentation & Presentation

**Data Status:** Compiled monthly macroeconomic and external trade dataset (January 2015 – December 2025; $N = 132$ monthly observations) harmonized from official releases of the **Pakistan Bureau of Statistics (PBS)** and the **State Bank of Pakistan (SBP)**.  
**Purpose:** Complete reproducible project documentation, data quality audit, exploratory and econometric analysis, weekly progress records, and presentation plan.

## Files in This Repository
- `01_project_charter.md` — Research question, objectives, scope, team responsibilities, milestones, and success criteria
- `02_data_source_and_dictionary.md` — PBS and SBP dataset provenance, compilation methodology, and complete 17-field data dictionary
- `03_data_quality_log.md` — Automated and manual data validation checks, accounting identity verifications, and cleaning decisions
- `04_analysis_plan.md` — Analytical sub-questions, statistical workflow, regression specification, and interpretation rules
- `05_genai_use_log.md` — Generative AI disclosure, prompt/task log, and human verification audit
- `06_weekly_progress_log_week1.md` — Week 1 meeting log (2026-11-06): Charter, scope, and PBS/SBP variable selection
- `06_weekly_progress_log_week2.md` — Week 2 meeting log (2026-11-13): Dataset compilation, dictionary, and quality checks
- `06_weekly_progress_log_week3.md` — Week 3 meeting log (2026-11-20): Descriptive summaries, regime comparisons, and core
`06_weekly_progress_log_week3.md` — Week 3 meeting log (2026-11-20): Descriptive summaries, regime comparisons, and core charts
- `06_weekly_progress_log_week4.md` — Week 4 meeting log (2026-11-27): OLS regression diagnostics, final report, and presentation readiness
- `07_final_report.md` — Complete empirical findings, statistical tables, policy interpretation, and study limitations
- `08_presentation_plan.md` — Structured slide-by-slide presentation guide and anticipated Q&A
- `pakistan_trade_deficit_pbs_sbp_2015_2025.csv` — Harmonized monthly dataset (132 rows × 17 columns)
- `pakistan_trade_deficit_analysis.ipynb` — Reproducible Jupyter Notebook containing all Python code, summary tables, regression output, and embedded charts
- `fig1_monthly_trade_trend.png` — Monthly merchandise exports, imports, and trade deficit time series (2015–2025)
- `fig2_regime_comparison.png` — Mean monthly trade metrics across four macroeconomic policy regimes
- `fig3_import_export_drivers.png` — Annual structural composition of imports vs. textile-concentrated exports
- `fig4_fx_deficit_drivers_scatter.png` — Bivariate scatter plots of energy/capital imports and PKR/USD depreciation against trade deficit dynamics

## Reproducibility Note
All numbers, tables, and visual findings in `07_final_report.md` and `08_presentation_plan.md` are generated directly from `pakistan_trade_deficit_pbs_sbp_2015_2025.csv` via `pakistan_trade_deficit_analysis.ipynb`.
