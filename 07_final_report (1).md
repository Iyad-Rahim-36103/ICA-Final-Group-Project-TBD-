# Final Report: Pakistan's Persistent Trade Deficit (2015–2025)

**Team:** TBD  
**Team Members:** Muhammad Wasay (36098, Coordinator); Iyad Rahim (36103, Data Lead); Kazi Abdul Majeed Abid (37175, Analysis Lead); Aiza Adil Kushtiwala (37270, Documentation & Presentation)  
**Dataset:** Harmonized monthly external trade and macroeconomic series from the Pakistan Bureau of Statistics (PBS) and State Bank of Pakistan (SBP), January 2015 – December 2025 ($N = 132$ months).  
**Status:** Verified empirical analysis based on official PBS and SBP data.

---

## 1. Executive Summary
Between January 2015 and December 2025, Pakistan recorded a merchandise trade deficit in **every single month** (132 out of 132 observations), accumulating a total merchandise trade shortfall of **USD 338.77 billion** on cumulative exports of **USD 281.86 billion** against cumulative imports of **USD 620.64 billion**. Across the 11-year period, merchandise exports financed an average of only **46.00%** of the country's monthly import bill (median **45.13%**).

Our empirical decomposition demonstrates that Pakistan's persistent trade deficit is rooted in a **dual structural asymmetry**:
1. **Rigid, Inelastic Import Dependence:** Three core commodity groups—**Petroleum (`$156.50B`, 25.2%)**, **Machinery (`$104.69B`, 16.9%)**, and **Food (`$79.31B`, 12.8%)**—accounted for **USD 340.50 billion**, or **54.9%** of total merchandise imports. Remarkably, the import bill for just these three essential categories exceeded Pakistan's entire merchandise export earnings (`$281.86B`) by **USD 58.64 billion**.
2. **Narrow, Low-Complexity Export Base:** Exports remained heavily concentrated in the **Textile Group**, which generated **USD 164.43 billion** (**58.3%** of total exports), leaving aggregate export receipts vulnerable to cotton crop cycles, energy pricing, and global apparel demand.

Statistical correlation and Ordinary Least Squares (OLS) regression analysis ($R^2 = 0.9127$, Adjusted $R^2 = 0.9092$) confirm that cyclical expansions in the trade deficit are overwhelmingly **import-driven** ($r = 0.9092$ between monthly imports and the deficit, vs. $r = 0.2603$ for exports). While cumulative **workers' remittances of USD 288.49 billion** offset **85.2%** of the cumulative trade gap, durable external stability requires structural export diversification and domestic energy/import substitution rather than episodic administrative import compression.

---

## 2. Research Question
> **What are the structural drivers behind Pakistan's persistent trade deficit over the last decade (2015–2025)?**

Specifically, we examine: (i) the magnitude and persistence of the monthly trade gap; (ii) how trade balances shifted across four macroeconomic policy regimes; (iii) the relative contributions of Petroleum, Machinery, and Food imports versus Textile exports; and (iv) the role of exchange rate depreciation (`PKR/USD`), SBP monetary policy, and workers' remittances.

---

## 3. Data and Methodology
We compiled `pakistan_trade_deficit_pbs_sbp_2015_2025.csv`, spanning **132 consecutive months** (`2015-01` to `2025-12`) across **17 variables**:
- **PBS External Trade Series:** Monthly merchandise exports (FOB), merchandise imports (CIF), trade balance, Textile Group exports, Food Group exports, Petroleum Group imports, Machinery Group imports, and Food Group imports (all standardized in **USD Millions**).
- **SBP Macroeconomic Series:** Monthly average interbank `PKR/USD` exchange rate, overseas workers' remittances (`USD Millions`), and the SBP target policy interest rate (`%`).
- **Derived Analytical Indicators:** Positive monthly trade deficit (`trade_deficit_usd_m = imports - exports`), export-to-import coverage ratio (`export_import_coverage_pct`), Pakistan fiscal year (`FY2014-15` to `FY2025-26`), and four structural macroeconomic regimes.

Data quality verification confirmed **zero missing values**, **zero duplicate rows**, and exact accounting consistency across all 132 months. Analysis was conducted in Python (`pandas`, `numpy`, `scipy.stats`, and `matplotlib`) in `pakistan_trade_deficit_analysis.ipynb`.

---

## 4. Empirical Findings

### 4.1 Decade-Wide Summary Statistics (Jan 2015 – Dec 2025)
| Indicator (Monthly Series, $N = 132$) | Mean | Median | Std. Dev. | Min | Max | 11-Year Cumulative (USD B) |
|---|---:|---:|---:|---:|---:|---:|
| Merchandise Exports (USD M) | 2,135.34 | 2,081.80 | 390.08 | 957.00 | 3,001.50 | $281.86B |
| Merchandise Imports (USD M) | 4,701.81 | 4,660.05 | 904.37 | 2,862.00 | 7,311.90 | $620.64B |
| **Merchandise Trade Deficit (USD M)** | **2,566.48** | **2,429.45** | **720.66** | **1,416.30** | **4,652.80** | **$338.77B** |
| Export-to-Import Coverage (%) | 46.00% | 45.13% | 7.29% | 29.86% | 61.48% | — |
| Textile Group Exports (USD M) | 1,245.71 | 1,233.75 | 225.60 | 522.00 | 1,778.00 | $164.43B (58.3% of Exp) |
| Petroleum Group Imports (USD M) | 1,185.62 | 1,139.90 | 354.14 | 632.40 | 2,182.60 | $156.50B (25.2% of Imp) |
| Machinery Group Imports (USD M) | 793.14 | 758.50 | 190.83 | 421.60 | 1,322.10 | $104.69B (16.9% of Imp) |
| Food Group Imports (USD M) | 600.86 | 583.55 | 154.21 | 327.40 | 1,079.70 | $79.31B (12.8% of Imp) |
| Workers' Remittances (USD M) | 2,185.50 | 2,045.85 | 545.59 | 1,472.50 | 3,493.50 | $288.49B (85.2% of Def) |
| Interbank Exchange Rate (PKR/USD) | 177.33 | 158.59 | 68.61 | 100.24 | 285.90 | — |
| SBP Policy Rate (%) | 10.88% | 9.12% | 5.20% | 5.75% | 22.00% | — |

### 4.2 Evolution Across Four Macroeconomic Policy Regimes
Grouping the 132 months by macroeconomic and exchange-rate regime reveals distinct structural phases (visualized in `fig2_regime_comparison.png`):

| Macroeconomic Policy Regime | Months | Mean Exports (USD M) | Mean Imports (USD M) | Mean Deficit (USD M) | Import Coverage (%) | Mean Petro Imports | Mean Mach. Imports | Mean PKR/USD | Mean Remit. (USD M) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **2015–2018: CPEC & Pegged PKR** | 42 | 1,815.85 | 4,323.35 | 2,507.51 | 42.66% | 986.77 | 851.03 | 106.00 | 1,646.46 |
| **2019–2020: Stabilization & COVID Shock** | 30 | 1,848.51 | 4,159.36 | 2,310.85 | 44.74% | 968.28 | 726.16 | 151.56 | 1,971.20 |
| **2021–2022: Post-COVID Commodity Boom** | 18 | 2,516.02 | 6,221.38 | 3,705.36 | 40.65% | 1,683.10 | 1,043.77 | 172.44 | 2,556.47 |
| **2023–2025: Import Controls & Adjustment** | 42 | 2,496.55 | 4,816.49 | 2,319.94 | 52.53% | 1,326.52 | 675.67 | 269.15 | 2,718.62 |

- **2015–2018 (CPEC Infrastructure Buildout & Overvalued Peg):** Maintaining the exchange rate near an average of **106.00 PKR/USD** artificially cheapened imports while eroding export competitiveness. Machinery imports surged to **USD 851.03M/month** (peaking in 2017–2018), widening the annual calendar deficit from **USD 22.23B in 2015** to **USD 37.81B in 2018** as import coverage fell to **37.46%** in 2017.
- **2019–2020 (IMF Stabilization & COVID-19 Contraction):** Transitioning toward a market-determined exchange rate (averaging **151.56 PKR/USD**) alongside COVID-19 global lockdowns compressed monthly imports to **USD 4,159.36M**, reducing the average monthly deficit to **USD 2,310.85M**.
- **2021–2022 (Post-COVID Stimulus & Global Commodity Shock):** Accommodative domestic monetary policy (policy rate held at 7.00%–8.25% through late 2021) combined with surging global oil, LNG, and food prices pushed monthly imports to an unprecedented **USD 6,221.38M/month** (peaking at **USD 7,311.90M** in late 2021). Although exports rose to **USD 2,516.02M/month**, the monthly trade deficit exploded to **USD 3,705.36M/month** (calendar-year deficits of **USD 44.29B in 2021** and **USD 39.62B in 2022**).
- **2023–2025 (Exchange Rate Realignment, Monetary Tightening & Import Compression):** Following steep rupee depreciation to **269.15 PKR/USD** average, record SBP policy rates (up to **22.00%**), and administrative Letter of Credit (LC) prioritization, machinery imports fell sharply to **USD 675.67M/month**, lifting import coverage to **52.53%** (and **58.81%** in calendar year 2023). However, as import restrictions eased in 2024–2025, the annual trade deficit re-widened from **USD 20.09B (2023)** to **USD 28.53B (2024)** and **USD 31.60B (2025)**—demonstrating that administrative compression suppresses rather than solves the underlying structural deficit.

### 4.3 Correlation and Multivariate OLS Regression Analysis
Bivariate Pearson correlations ($N = 132$) with `trade_deficit_usd_m` establish the hierarchy of structural drivers:
- **Total Imports (`imports_usd_m`):** $r = +0.9092$ ($p = 2.68 	imes 10^{-51}$) — dominant determinant of monthly deficit swings.
- **Machinery Imports (`machinery_imports_usd_m`):** $r = +0.8742$ ($p = 1.33 	imes 10^{-42}$) — highly cyclical capital-goods driver.
- **Petroleum Imports (`petroleum_imports_usd_m`):** $r = +0.7349$ ($p = 1.11 	imes 10^{-23}$) — core energy-import vulnerability.
- **Food Imports (`food_imports_usd_m`):** $r = +0.5374$ ($p = 3.05 	imes 10^{-11}$) — recurring palm oil, wheat, and pulses import pressure.
- **SBP Policy Rate (`sbp_policy_rate_pct`):** $r = -0.3109$ ($p = 2.85 	imes 10^{-4}$) — tighter monetary policy correlates with dampened import demand.
- **Total Exports (`exports_usd_m`):** $r = +0.2603$ ($p = 0.0026$) — positive raw correlation reflects common global trade cycles (exports and imports both expand during global booms and contract during COVID-19).

To isolate conditional effects, we estimated an OLS regression of `trade_deficit_usd_m` on key structural drivers ($R^2 = 0.9127$, Adjusted $R^2 = 0.9092$, $N = 132$):

| Predictor Variable | OLS Coefficient ($eta$) | Std. Error | $t$-Statistic | $p$-Value | Economic Interpretation (Holding Other Drivers Constant) |
|---|---:|---:|---:|---:|---|
| Intercept | -24.9108 | 143.8854 | -0.17 | 0.8628 | Baseline intercept (statistically indistinguishable from zero) |
| `petroleum_imports_usd_m` | +0.9407 | 0.1022 | +9.20 | $<0.0001$ | Each +$1M in petroleum imports widens the monthly deficit by ~$0.94M |
| `machinery_imports_usd_m` | +2.1562 | 0.1532 | +14.08 | $<0.0001$ | Each +$1M in machinery imports associates with +$2.16M deficit expansion (co-moving with industrial/raw-material imports) |
| `food_imports_usd_m` | +1.0608 | 0.2041 | +5.20 | $<0.0001$ | Each +$1M in food imports widens the monthly deficit by ~$1.06M |
| `textile_exports_usd_m` | -0.5251 | 0.1758 | -2.99 | 0.0034 | Each +$1M in textile exports narrows the monthly deficit by ~$0.53M |
| `pkr_usd_rate` | -1.2261 | 0.4911 | -2.50 | 0.0138 | Each +1 PKR/USD depreciation narrows the monthly deficit by ~$1.23M |

---

## 5. Economic Interpretation
1. **Growth–Deficit Trap ("Stop–Go" Cycles):** Whenever Pakistan stimulates domestic investment and industrial output, machinery (`r = 0.8742`) and energy (`r = 0.7349`) imports surge immediately, while textile-dominated exports (`58.3%` share) cannot scale rapidly enough to finance the import bill.
2. **Remittances as a Cushion, Not a Structural Cure:** Workers' remittances grew impressively from **USD 19.38B in 2015** to **USD 39.63B in 2025** (cumulative **USD 288.49B**), financing **85.2%** of the cumulative merchandise trade deficit. However, relying on remittance inflows to cover a chronic structural trade gap leaves external reserves exposed whenever global commodity prices spike.
3. **Why Administrative Import Controls Fail Long-Term:** The 2023 import compression temporarily boosted export-to-import coverage to **58.81%** by starving industry of machinery and intermediate inputs (`machinery_imports_usd_m` fell 35% from 2021–2022 levels), which dampened subsequent export capacity and caused the deficit to rebound in 2024–2025 once controls were relaxed.

---

## 6. Limitations
1. **Macroeconomic Endogeneity:** In monthly observational data, exchange rates (`pkr_usd_rate`), interest rates, and import volumes respond simultaneously to external balance-of-payments crises and IMF program conditions. Thus, OLS coefficients measure conditional historical associations rather than strict structural elasticities.
2. **FOB vs. CIF Valuation Gap:** PBS records exports FOB and imports CIF; freight and insurance costs embedded in CIF import values slightly overstate the pure merchandise gap.
3. **Provisional Late-2025 Data:** Monthly trade figures for late 2025 reflect PBS Advance Releases and may undergo minor customs revisions.
4. **Exclusion of Services & Debt Servicing:** The analysis focuses on merchandise trade and remittances; IT/services exports and external debt interest payments also affect the broader current account balance.

---

## 7. Conclusion
Pakistan's persistent trade deficit over 2015–2025 (**USD 338.77 billion** cumulative; **46.00%** average import coverage) is not a temporary cyclical anomaly—it is a structural imbalance driven by **inelastic energy, capital, and food import dependencies (54.9% of imports)** paired with **narrow textile export concentration (58.3% of exports)**. Breaking Pakistan's recurring boom–bust external cycle requires shifting policy from short-term import suppression toward export diversification beyond basic textiles, domestic renewable/indigenous energy transition, and agricultural productivity gains to curb edible-oil and wheat import bills.

---

## 8. Team Contribution Statement
- **Muhammad Wasay (36098 — Coordinator):** Led weekly team coordination, milestone tracking, rubric compliance checks, and cross-document numerical verification.
- **Iyad Rahim (36103 — Data Lead):** Compiled and harmonized the 132-month PBS and SBP dataset (`pakistan_trade_deficit_pbs_sbp_2015_2025.csv`), authored `02_data_source_and_dictionary.md`, and conducted the data quality audit (`03_data_quality_log.md`).
- **Kazi Abdul Majeed Abid (37175 — Analysis Lead):** Developed `pakistan_trade_deficit_analysis.ipynb`, executed descriptive, regime-level, correlation, and OLS regression analyses, and produced all four figures.
- **Aiza Adil Kushtiwala (37270 — Documentation & Presentation):** Maintained the four weekly progress logs (`06_weekly_progress_log_week1.md`–`week4.md`) and `05_genai_use_log.md`, synthesized `07_final_report.md`, and designed `08_presentation_plan.md`.

All members reviewed and approved the final code, data, and report.
