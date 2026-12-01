# Data Quality Log

## File inspected
`pakistan_trade_deficit_pbs_sbp_2015_2025.csv` — **132 rows and 17 columns** (covering every month from January 2015 through December 2025).

## Checks and results
| Check | Method / Rule | Result | Decision |
|---|---|---|---|
| Row and column count | `df.shape` in pandas | 132 rows, 17 columns (11 full calendar years × 12 months) | Verified & recorded |
| Missing values | `df.isnull().sum()` across all columns | 0 missing values in all 17 columns | No imputation required |
| Duplicate records | `df.duplicated().sum()` | 0 duplicate rows | No rows removed |
| Primary key uniqueness | `df['month'].nunique()` | 132 unique `YYYY-MM` timestamps with no gaps | Accepted |
| Data types | `df.dtypes` inspection | 4 string/categorical fields, 1 integer year field, 12 float numeric fields | Accepted |
| Accounting identity 1 | Verify `exports_usd_m - imports_usd_m == trade_balance_usd_m` | Exact match across all 132 rows (max rounding diff ≤ 0.1 USD M) | Accepted |
| Accounting identity 2 | Verify `trade_deficit_usd_m == -trade_balance_usd_m` | Exact match across all 132 rows (all 132 months recorded a trade deficit) | Accepted |
| Coverage ratio check | Verify `(exports_usd_m / imports_usd_m) * 100` | Matches `export_import_coverage_pct` within 0.01 percentage points | Accepted |
| Sub-category bounds | Confirm `textile_exports + food_exports < exports` and `petroleum + machinery + food_imports < imports` | Satisfied in 100% of rows; component shares align with PBS commodity weights | Accepted |
| Plausible economic ranges | Verify positive trade/remittance/FX values and historical crisis markers | COVID shock dip in Apr–May 2020 (`$957.0M` exports), FY22 import peak (`$7,311.9M` max monthly imports), and Dec 2025 PBS provisional release (`$2,269.0M` exports, `$6,109.0M` imports) verified | Accepted |

## Cleaning and harmonization decisions
- **Standardized Sign Convention:** PBS reports the trade balance as a negative number (`trade_balance_usd_m`, mean `-$2,566.48M`). To make correlation signs and regression coefficients intuitive for readers (where positive coefficients indicate drivers that *widen* the deficit), we created `trade_deficit_usd_m = imports_usd_m - exports_usd_m` (mean `+$2,566.48M`) alongside `trade_balance_usd_m`.
- **Policy Regime Tagging:** Added `policy_regime` to group the 132 months into four recognized macroeconomic episodes in Pakistan's 2015–2025 external sector history so group-level comparisons reflect structural policy shifts rather than arbitrary calendar splits.
- **No Row Deletions or Winsorization:** Extreme months (such as the April 2020 COVID-19 lockdown export trough of `$957.0M` and the late-2021/early-2022 global commodity surge) represent genuine historical shocks rather than measurement errors and were retained intact.

## Remaining concerns and limitations
1. **Provisional Late-2025 Figures:** PBS monthly trade numbers for late 2025 (including November and December 2025) are sourced from PBS Advance Releases, which are subject to minor retrospective customs revisions in subsequent Annual Analytical Reports.
2. **FOB vs. CIF Valuation Asymmetry:** Because PBS values exports FOB and imports CIF, roughly 6%–9% of the reported merchandise import bill reflects international freight and insurance charges rather than merchandise value alone.
3. **Merchandise-Only Scope:** The dataset captures merchandise (goods) trade and workers' remittances; it excludes the services trade balance (such as ICT exports and transport service imports) and primary income interest payments on external debt.
