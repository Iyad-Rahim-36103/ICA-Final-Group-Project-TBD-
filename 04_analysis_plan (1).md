# Analysis Plan

## Analytical sub-questions
To answer our primary research question—*What are the structural drivers behind Pakistan's persistent trade deficit over the last decade (2015–2025)?*—we structured our empirical workflow around five specific sub-questions:

1. **Persistence & Magnitude:** How large was Pakistan's cumulative merchandise trade deficit between January 2015 and December 2025, and what share of the import bill was financed by merchandise exports (`export_import_coverage_pct`)?
2. **Import-Driven vs. Export-Driven Volatility:** Are fluctuations in Pakistan's monthly trade deficit driven primarily by import surges or export contractions?
3. **Structural Import Rigidity:** What share of Pakistan's total import bill is concentrated in three essential, price-inelastic commodity groups—Petroleum, Machinery, and Food—and how strongly does each drive the monthly deficit?
4. **Export Concentration:** To what extent do Pakistan's exports remain concentrated in the Textile Group, and how has this limited export responsiveness?
5. **Macroeconomic Adjustment & Remittance Offset:** How did exchange rate depreciation (`pkr_usd_rate`) and SBP monetary tightening (`sbp_policy_rate_pct`) across the four policy regimes affect the trade gap, and what proportion of the cumulative deficit was offset by workers' remittances (`remittances_usd_m`)?

## Planned analytical steps
1. **Data Ingestion & Integrity Audit:** Load `pakistan_trade_deficit_pbs_sbp_2015_2025.csv` in Python (`pandas`), verify shape `(132, 17)`, data types, missingness, and accounting identities.
2. **Decade & Annual Aggregations:** Compute cumulative 11-year totals (2015–2025), monthly means/medians/standard deviations, and calendar-year totals in USD billions.
3. **Macroeconomic Regime Comparison:** Group observations by `policy_regime` (4 periods) and compare mean monthly exports, imports, trade deficit, import coverage ratio, petroleum/machinery imports, exchange rate, and remittances.
4. **Structural Commodity Decomposition:** Calculate cumulative and annual shares of Textile and Food exports within total exports, and Petroleum, Machinery, and Food imports within total imports.
5. **Bivariate Correlation Analysis:** Compute Pearson correlation coefficients ($r$) and two-tailed $p$-values between `trade_deficit_usd_m` and candidate structural drivers (`imports_usd_m`, `exports_usd_m`, `petroleum_imports_usd_m`, `machinery_imports_usd_m`, `food_imports_usd_m`, `textile_exports_usd_m`, `pkr_usd_rate`, `sbp_policy_rate_pct`, `remittances_usd_m`).
6. **Multivariate OLS Regression Decomposition:** Estimate an Ordinary Least Squares (OLS) linear model decomposing `trade_deficit_usd_m` as a function of `petroleum_imports_usd_m`, `machinery_imports_usd_m`, `food_imports_usd_m`, `textile_exports_usd_m`, and `pkr_usd_rate` to evaluate partial effects holding other drivers constant.
7. **Visualization Suite:** Generate four labeled figures:
   - `fig1_monthly_trade_trend.png`: Dual-panel monthly time series of exports, imports, and trade deficit (2015–2025).
   - `fig2_regime_comparison.png`: Grouped bar chart comparing mean monthly exports, imports, and deficit across the four policy regimes.
   - `fig3_import_export_drivers.png`: Side-by-side stacked annual bar charts illustrating inelastic import bundles vs. textile-heavy exports.
   - `fig4_fx_deficit_drivers_scatter.png`: Bivariate scatter plots linking energy/capital imports and PKR/USD depreciation to trade deficit behavior.
8. **Synthesis & Limitations Review:** Translate statistical results into clear economic findings while explicitly documenting endogeneity, external global price shocks, and policy-control caveats.

## Interpretation rules
- **Avoid Naive Causal Claims:** Contemporaneous correlations in monthly macro time series capture co-movement and accounting structure; for example, administrative import/LC restrictions in 2022–2023 compressed imports simultaneously with PKR depreciation, so regression coefficients must be interpreted as conditional historical associations rather than structural elasticities alone.
- **Distinguish Volume vs. Global Price Shocks:** Record petroleum and food import bills in 2021–2022 reflected both domestic demand recovery and global commodity price spikes following supply-chain disruptions and the Russia–Ukraine conflict.
- **Verify Every Figure:** Every number quoted in `07_final_report.md` and `08_presentation_plan.md` must match the executed Python notebook output verbatim.
