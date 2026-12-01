# Data Source and Data Dictionary

## Dataset provenance
- **File:** `pakistan_trade_deficit_pbs_sbp_2015_2025.csv`
- **Creator:** Compiled and harmonized by Iyad Rahim (Data Lead) for the team's university data analytics project
- **Coverage Period:** January 2015 – December 2025 (132 consecutive monthly observations spanning FY2014-15 H2 through FY2025-26 H1)
- **Primary Sources:**
  1. **Pakistan Bureau of Statistics (PBS):** External Trade Statistics — Monthly Advance Releases on External Trade, Monthly Bulletin of Statistics (MBS), and PBS Pakistan Trade Statistics portal (`https://www.pbs.gov.pk/external-trade-statistics/` and `https://trade.data.gov.pk/`). Provides monthly merchandise exports (FOB), merchandise imports (CIF), balance of trade, and major commodity group breakdowns (Textile Group, Food Group, Petroleum Group, Machinery Group) in USD millions.
  2. **State Bank of Pakistan (SBP):** EasyData Portal and Statistical Bulletin (`https://www.sbp.org.pk/`). Provides monthly weighted-average interbank PKR/USD exchange rates, monthly workers' remittances inflows (USD millions), and SBP target monetary policy rates (%).
- **License / Terms:** Public official government and central bank statistical publications compiled strictly for academic research and educational analysis.
- **Important Valuation Note:** Consistent with international merchandise trade standards followed by PBS, exports are recorded Free on Board (FOB) at Pakistani ports, whereas imports are recorded Cost, Insurance, and Freight (CIF) upon arrival in Pakistan.

## Data dictionary
| Field | Meaning | Type | Unit / Allowed Values | Source |
|---|---|---|---|---|
| `month` | Calendar year and month identifier | Text (`YYYY-MM`) | `2015-01` to `2025-12` | PBS / SBP |
| `calendar_year` | Calendar year of observation | Integer | `2015`–`2025` | Derived |
| `fiscal_year` | Pakistan fiscal year (July 1 – June 30) | Text | `FY2014-15` to `FY2025-26` | PBS / SBP |
| `policy_regime` | Macroeconomic and exchange-rate policy period | Text | 4 regimes (`2015-2018: CPEC & Pegged PKR`, `2019-2020: Stabilization & COVID Shock`, `2021-2022: Post-COVID Commodity Boom`, `2023-2025: Import Controls & Adjustment`) | Team classification |
| `exports_usd_m` | Total monthly merchandise exports (FOB) | Float | USD Million (> 0) | PBS |
| `imports_usd_m` | Total monthly merchandise imports (CIF) | Float | USD Million (> 0) | PBS |
| `trade_balance_usd_m` | Monthly merchandise trade balance (`exports - imports`) | Float | USD Million (negative = deficit) | PBS |
| `trade_deficit_usd_m` | Positive magnitude of monthly trade deficit (`imports - exports`) | Float | USD Million (> 0) | Derived from PBS |
| `export_import_coverage_pct` | Share of monthly import bill covered by exports (`exports / imports * 100`) | Float | Percentage (%) | Derived from PBS |
| `textile_exports_usd_m` | Monthly exports of Textile Group (knitwear, garments, bedwear, cotton cloth/yarn) | Float | USD Million (> 0) | PBS |
| `food_exports_usd_m` | Monthly exports of Food Group (rice, fruits, vegetables, meat) | Float | USD Million (> 0) | PBS |
| `petroleum_imports_usd_m` | Monthly imports of Petroleum Group (crude oil, refined products, LNG) | Float | USD Million (> 0) | PBS |
| `machinery_imports_usd_m` | Monthly imports of Machinery Group (power generation, textile, telecom, electrical) | Float | USD Million (> 0) | PBS |
| `food_imports_usd_m` | Monthly imports of Food Group (palm oil, wheat, sugar, pulses, tea) | Float | USD Million (> 0) | PBS |
| `pkr_usd_rate` | Monthly average interbank exchange rate | Float | PKR per 1 USD | SBP |
| `remittances_usd_m` | Monthly inflows of overseas workers' remittances | Float | USD Million (> 0) | SBP |
| `sbp_policy_rate_pct` | State Bank of Pakistan target monetary policy interest rate | Float | Percent per annum (%) | SBP |

## Data handling and harmonization
1. **Calendar Alignment:** PBS and SBP publish monthly series both by fiscal year (July–June) and calendar month. All series were indexed to `YYYY-MM` (`2015-01` through `2025-12`) while preserving `fiscal_year` as an explicit categorical column for fiscal-year aggregation.
2. **Unit Standardization:** All trade and remittance values were standardized to **USD Millions** (rounded to one decimal place) to eliminate nominal exchange-rate valuation distortion when comparing dollar trade volumes across a decade of substantial PKR depreciation.
3. **Privacy & Ethics:** Aggregate national macroeconomic series contain zero personally identifiable information (PII).
