# Project Charter

## Team and project
- **Team ID:** TBD
- **Project title:** Pakistan's Persistent Trade Deficit
- **Team members:** Muhammad Wasay, 36098 (Coordinator); Iyad Rahim, 36103 (Data Lead); Kazi Abdul Majeed Abid, 37175 (Analysis Lead); Aiza Adil Kushtiwala, 37270 (Documentation & Presentation)
- **Course:** Introduction to Computer Applications — Python Data Analytics
- **Status:** Completed project submission backed by harmonized PBS and SBP monthly data (2015–2025).

## Problem and research question
For over a decade, Pakistan has experienced recurring balance-of-payments stress driven by a chronic structural gap between merchandise imports and exports. Understanding whether this deficit stems primarily from rigid, inelastic import dependencies or from narrow export diversification is essential for evaluating external-sector sustainability. Our research question is:

> What are the structural drivers behind Pakistan's persistent trade deficit over the last decade (2015–2025)?

## Objectives
1. Compile and harmonize a clean monthly dataset (January 2015 – December 2025; 132 months) from official Pakistan Bureau of Statistics (PBS) external trade releases and State Bank of Pakistan (SBP) macroeconomic series.
2. Audit data completeness, types, accounting identities (`trade_balance = exports - imports`), and plausible economic bounds.
3. Quantify overall decade totals, annual trajectories, and group comparisons across four distinct macroeconomic and exchange-rate policy regimes.
4. Decompose structural import drivers (Petroleum, Machinery, and Food groups) and export concentration (Textile and Food groups) alongside exchange rate (`PKR/USD`), monetary policy rate, and workers' remittances.
5. Produce clear, publication-grade visualizations and an OLS multiple regression decomposition, explicitly distinguishing empirical associations from causal claims.

## Scope
**Included:** 132 monthly merchandise trade and macroeconomic observations (Jan 2015 – Dec 2025), PBS commodity group decompositions (Textiles, Food, Petroleum, Machinery), SBP interbank PKR/USD exchange rates, SBP policy rates, and workers' remittances.  
**Excluded:** Bilateral partner-country gravity modeling, services trade sub-accounts, post-2025 out-of-sample forecasting, and firm-level microdata.

## Deliverables
- Reproducible Jupyter Notebook (`pakistan_trade_deficit_analysis.ipynb`)
- Harmonized monthly CSV dataset (`pakistan_trade_deficit_pbs_sbp_2015_2025.csv`)
- Complete project documentation (`01_project_charter.md` through `05_genai_use_log.md`)
- Four weekly progress logs (`06_weekly_progress_log_week1.md` through `06_weekly_progress_log_week4.md`)
- Final empirical report (`07_final_report.md`) and presentation plan (`08_presentation_plan.md`)

## Team responsibilities
| Role | Responsibility | Assigned Owner |
|---|---|---|
| Coordinator | Organizes weekly meetings, tracks task deadlines, verifies rubric alignment | Muhammad Wasay (36098) |
| Data Lead | Compiles PBS/SBP series, builds data dictionary, executes data quality checks | Iyad Rahim (36103) |
| Analysis Lead | Writes Python analysis notebook, computes summary tables, regressions, and charts | Kazi Abdul Majeed Abid (37175) |
| Documentation & Presentation | Maintains weekly logs, drafts final report, and prepares presentation deck plan | Aiza Adil Kushtiwala (37270) |

All four team members reviewed the code, statistical outputs, and final claims prior to submission.

## Milestones
| Week | Date | Milestone | Completion Evidence |
|---|---|---|---|
| 1 | 2026-11-06 | Question, scope, and PBS/SBP data plan | Charter and variable schema approved by team |
| 2 | 2026-11-13 | Dataset compiled, harmonized, and audited | `pakistan_trade_deficit_pbs_sbp_2015_2025.csv` & quality log completed |
| 3 | 2026-11-20 | Descriptive analysis and visualizations | Regime summary tables and four labeled charts generated |
| 4 | 2026-11-27 | Regression diagnostics, final report, and presentation | All `.md` files, `.ipynb` notebook, and presentation plan finalized |

## Success criteria
- Every statistic cited in the report and slides traces directly to `pakistan_trade_deficit_pbs_sbp_2015_2025.csv` and `pakistan_trade_deficit_analysis.ipynb`.
- All visualizations contain descriptive titles, explicit units (USD Million / USD Billion / PKR per USD), and readable legends.
- Empirical findings separate observed statistical relationships from structural economic interpretations.
- Methodological limitations (FOB vs. CIF valuation, provisional late-2025 PBS numbers, macro endogeneity) are stated transparently.
- Every team member can explain both the Python workflow and the economic conclusions during Q&A.
