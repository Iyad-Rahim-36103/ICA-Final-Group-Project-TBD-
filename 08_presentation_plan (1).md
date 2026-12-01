# Presentation Plan (5–7 Minutes)

## Slide 1 — Title, Team & Research Question (45 seconds)
**Headline:** Pakistan's Persistent Trade Deficit (2015–2025): What Are the Structural Drivers?  
- **Team:** TBD — Muhammad Wasay (36098), Iyad Rahim (36103), Kazi Abdul Majeed Abid (37175), Aiza Adil Kushtiwala (37270).
- **Dataset:** 132 monthly observations (Jan 2015 – Dec 2025) harmonized from official **Pakistan Bureau of Statistics (PBS)** and **State Bank of Pakistan (SBP)** publications.
- **Core Hook:** Pakistan ran a merchandise trade deficit in **all 132 consecutive months**, totaling **USD 338.77 billion** over 11 years.

## Slide 2 — Data Provenance & Quality Audit (45 seconds)
**Headline:** A Clean, Verified 11-Year Monthly Dataset (`132 rows × 17 columns`)  
- Show data dictionary highlights: PBS merchandise exports (FOB), imports (CIF), Textile/Food/Petroleum/Machinery commodity groups, plus SBP interbank PKR/USD rate, remittances, and policy rate.
- Report data quality checks (`03_data_quality_log.md`): **0 missing values**, **0 duplicate rows**, exact accounting verification (`trade_balance = exports - imports`), and standardized USD Million units.

## Slide 3 — Decade Trajectory & Policy Regimes (90 seconds)
**Headline:** Import Surges—Not Export Collapses—Drive Boom–Bust Deficit Cycles  
- Display **`fig1_monthly_trade_trend.png`** and **`fig2_regime_comparison.png`**.
- State key metrics:
  - Decade monthly averages: **Exports = $2,135M**, **Imports = $4,702M**, **Deficit = $2,566M** (**46.00%** average import coverage).
  - Peak stress in **2021–2022 (Post-COVID Commodity Boom)**: deficit surged to **$3,705M/month** ($44.29B in CY2021).
  - **2023–2025 Adjustment**: PKR depreciation (to ~281 PKR/USD) and LC controls lifted import coverage to **52.53%**, but the deficit rebounded to **$31.60B in 2025** once controls eased.

## Slide 4 — Structural Asymmetry: Inelastic Imports vs. Textile Exports (90 seconds)
**Headline:** Three Essential Import Groups Exceed Pakistan's Entire Export Earnings  
- Display **`fig3_import_export_drivers.png`** and **`fig4_fx_deficit_drivers_scatter.png`**.
- Highlight the structural imbalance:
  - **Inelastic Imports (`$340.50B`, 54.9% of imports):** Petroleum (**25.2%**), Machinery (**16.9%**), and Food (**12.8%**) alone exceeded total exports (**$281.86B**) by **$58.64B**.
  - **Export Concentration:** Textiles account for **58.3%** (**$164.43B**) of all exports.
  - **OLS Regression ($R^2 = 0.9127$):** Machinery ($r = 0.87$, $t = 14.08$), Petroleum ($r = 0.73$, $t = 9.20$), and Food ($r = 0.54$, $t = 5.20$) are highly significant deficit drivers, while PKR depreciation ($eta = -1.23$, $p = 0.014$) and textile growth ($eta = -0.53$, $p = 0.003$) help narrow the gap.

## Slide 5 — Remittance Cushion, Limitations & Policy Takeaways (60 seconds)
**Headline:** Remittances Offset 85.2% of the Deficit, But Structural Reform Is Essential  
- **Remittance Buffer:** Workers' remittances (**$288.49B** cumulative, rising to **$39.63B in 2025**) covered **85.2%** of the cumulative trade gap.
- **Limitations:** Macro endogeneity between FX/policy rates and import controls, FOB vs. CIF valuation difference, and provisional late-2025 PBS numbers.
- **Takeaway:** Administrative import compression creates a "stop–go" growth trap; sustainable adjustment requires export diversification beyond textiles and domestic energy/agricultural import substitution.

---

## Likely Q&A Preparation
**Q1: Why is `exports_usd_m` positively correlated with `trade_deficit_usd_m` ($r = +0.26$) in bivariate correlation, yet negative in the OLS regression?**  
**A:** In raw monthly time series, both exports and imports rise together during global economic expansions (such as 2021–2022) and fall together during global lockdowns (April–May 2020). Because imports are more than twice as large as exports, global booms widen the absolute deficit even as exports grow. Once our multiple OLS regression holds import components constant, higher textile exports carry a statistically significant negative coefficient ($eta = -0.5251$, $p = 0.0034$), confirming that export growth narrows the deficit.

**Q2: Did the sharp PKR depreciation between 2018 and 2023 solve the trade deficit?**  
**A:** Exchange rate depreciation (from ~106 PKR/USD in 2015–2018 to ~269 PKR/USD in 2023–2025) helped raise average export-to-import coverage from **42.66%** to **52.53%**, and carries a significant negative partial effect ($eta = -1.2261$, $p = 0.0138$). However, because over half of Pakistan's imports consist of price-inelastic essentials (petroleum, machinery, basic food) and exports remain concentrated in import-dependent textiles, depreciation alone could not eliminate the deficit without accompanying administrative controls and structural export diversification.

**Q3: Why did the trade deficit widen again in 2024 ($28.53B) and 2025 ($31.60B) after narrowing to $20.09B in 2023?**  
**A:** The 2023 narrowing relied heavily on temporary administrative import/LC restrictions and a 22% policy rate, which compressed machinery and industrial input imports. Once restrictions were lifted in 2024–2025 to restore industrial activity, import demand rebounded faster than export earnings, demonstrating the limits of administrative compression.
