# Financial Distress Early Warning Model: India

Excel model that screens 15 NSE-listed companies for financial distress using the Altman Z-Score and Piotroski F-Score.

## Features
- Z-Score and F-Score tabs, combined into a final verdict per company
- Dashboard with four charts (Z-Score ranking, risk map, zone split, sector comparison)
- Sensitivity panel: shock revenue, EBIT, liabilities or market cap and see if a company's zone flips
- Backtest on Reliance Communications (Z' score flagged distress in FY2016-FY2018, before the 2019 insolvency)

## Key results
11 companies Safe, 1 Grey, 3 Distress. Weakest: SpiceJet, InterGlobe Aviation, Adani Green Energy.

## Files
- fin_distress_shanghavi.xlsx: the model
- Financial_Distress_Model_Report.pdf: full research note
- dashboard.png: dashboard screenshot

## Data and tools
Screener.in (FY2025-FY2026), Microsoft Excel. All figures in INR Crores.

## Limitations
Small sample, proxies for some inputs, single-company backtest. See the report for details.
