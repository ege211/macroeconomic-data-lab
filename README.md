# Macroeconomic Data Lab

Student research portfolio of Ege Umut Can (FMV Işık High School, Istanbul): independent research on how firms and central banks make decisions.

Live site: https://ege211.github.io/macroeconomic-data-lab/

## Main results

| Question | Result | Limit |
|---|---|---|
| How much stock does Inditex hold compared with H&M? | 66 to 94 days of cost of sales against 118 to 149, fiscal years 2019 to 2025 | Different year-ends and cost definitions; does not show the cause |
| What do investment banks do with their money when fees fall? | Staff pay at Moelis rose from 59% of revenue in 2021 to 84% in 2023 | Eight firms, five years |
| Does annual-report text help predict profit margins? | No (p = 0.23 against accounting ratios) | 30 firms, 20 forecasts in the test set |
| Can public data warn of a banking crisis a year ahead? | Crises caught rose from 4 to 9 of 19 | All nine began in 2008, so the result is unstable |
| How far below inflation was Turkey's policy rate? | Real rate of -40.9% in November 2022 | Past inflation and the policy rate, not bank loan rates |

## What is here

- `index.html`: the whole site in one file.
- `papers/`: PDFs of the essays, papers and case studies, and my CV.
- `data/`: the data behind the charts. Each file has a source column.
  - `turkstat_cpi_monthly.csv`, `tcmb_policy_rate_changes.csv`, `turkey_real_policy_rate_monthly.csv`: Turkish inflation and policy rate, January 2019 to November 2026.
  - `inditex_hm_inventory.csv`: net sales, cost of sales and inventories of Inditex and H&M, fiscal years 2019 to 2025.

The five-country chart uses the World Bank Open Data API v2, indicators `NY.GDP.MKTP.KD.ZG` (real GDP growth) and `FP.CPI.TOTL.ZG` (CPI inflation), 2019 to 2025. The page shows saved values first, then replaces them with live values. If the request fails, the saved values stay on screen.

## Formulas

- Real rate = (1 + policy rate) / (1 + annual CPI inflation) - 1, with the policy rate in force at the end of each month
- Days of inventory = year-end inventories / cost of sales x 365

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Related repositories

- https://github.com/ege211/strategic-capital-allocation-investment-banking
- https://github.com/ege211/ai-assisted-equity-valuation
- https://github.com/ege211/global-financial-crisis-ews
- https://github.com/ege211/sports-finance-performance
