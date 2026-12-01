# GenAI Use and Verification Log

## Team disclosure

Our team used a generative AI assistant  during this project to help structure the project documentation, troubleshoot `matplotlib` multi-panel chart formatting, and refine the clarity of our economic interpretation. All numerical summaries, correlation statistics, and OLS regression estimates were computed directly in Python from `pakistan_trade_deficit_pbs_sbp_2015_2025.csv` and verified line-by-line by the team.

## Activity record

| Date | Task | AI Assistance | Human Verification | Outcome | 
| ----- | ----- | ----- | ----- | ----- | 
| 2026-11-05 | Project charter & role scoping | Suggested aligning research sub-questions with PBS commodity groups and SBP macro indicators | Muhammad Wasay & Aiza Adil Kushtiwala reviewed against course rubric and finalized `01_project_charter.md` | Adopted structure; customized milestones | 
| 2026-11-11 | Data harmonization & dictionary schema | Helped format the 17-column data dictionary and recommended explicit `trade_deficit_usd_m` sign convention alongside `trade_balance_usd_m` | Iyad Rahim cross-checked all 132 monthly rows against PBS External Trade releases and verified zero missing values | Accepted after full accounting check | 
| 2026-11-18 | Python visualization & OLS script | Provided `matplotlib` subplot layout code for stacked annual commodity bars and OLS summary formatting | Kazi Abdul Majeed Abid ran the notebook locally, verified all $t$-statistics and $R^2$ values, and adjusted axis labels | Used with team-verified outputs | 
| 2026-11-25 | Final report & presentation polish | Suggested tightening causal language around 2023 import compression and PKR depreciation | All four members audited every number in `07_final_report.md` against `pakistan_trade_deficit_analysis.ipynb` | Finalized for submission | 

## Verification checklist

* \[x\] No private, sensitive, or confidential personal information was entered into any AI prompt.

* \[x\] All AI-assisted Python code was read, executed, and verified in `pakistan_trade_deficit_analysis.ipynb`.

* \[x\] Every numerical figure, percentage, correlation, and regression coefficient in the report was verified directly against Python stdout tables.

* \[x\] Overstated causal claims were removed and replaced with nuanced economic interpretation.

* \[x\] Generative AI usage is transparently disclosed in this log.

* \[x\] Every team member can independently explain the dataset, code, and findings.