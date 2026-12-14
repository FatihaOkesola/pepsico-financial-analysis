# PepsiCo Financial Statement Analysis

Profitability, earnings quality and financial position of PepsiCo, Inc. (NYSE: PEP), fiscal years 2017–2025.

## Question

What has driven PepsiCo's profitability from 2017 to 2025, how sustainable are its earnings, and is its financial position strong enough to support them?

## Findings

PepsiCo remains a profitable and cash-generative company, but the quality of that performance is more mixed than revenue growth and return on equity alone suggest.

- **Profitability.** Net revenue grew every year, from $63.5 billion in FY2017 to $93.9 billion in FY2025, and gross margin held at 53–55%. Costs and charges below gross profit grew faster than revenue, so operating margin fell from 16.2% to 12.2%. North American margins declined, while most international segments improved. Normalised return on equity of about 50% rests mainly on financial leverage of 5–6 times.
- **Earnings quality.** Normalised net income shows persistence around a higher base, rising from about $7.1–7.5 billion in FY2018–FY2020 to $9.1–9.6 billion in FY2023–FY2024 after a charge-driven dip in FY2022. Cash from operations exceeded consolidated net income in every year except FY2018. Acquired-brand impairments were recorded in FY2022, FY2023 and FY2025; excluding selected material charges, operating margin has been broadly flat at about 14% since FY2023.
- **Financial position.** On the measures analysed, the balance sheet supports current earnings and obligations. Since FY2022, debt to reported EBITDA has risen from 2.74x to 3.29x and interest coverage has fallen from 10.3x to 6.25x, partly because of the Rockstar impairment and partly because borrowing costs rose with higher debt and a higher implied average cost of debt.

## Data

All figures come from PepsiCo's annual reports on Form 10-K, filed with the SEC. Financial statement data is extracted from SEC EDGAR's XBRL company facts and validated against the printed 10-Ks: all 210 extracted values from 2017 to 2025 match the filings. Segment results, gross interest expense, one-off items and the foreign exchange effect on revenue growth come from the notes and MD&A of the filings. Each extracted value records its source filing, and every derived measure is calculated transparently in the model.

## Repository

| Folder | Contents |
| --- | --- |
| `report/` | `PepsiCo_FSA_Report.pdf`: the full analysis, findings, limitations and sources |
| `analysis/` | `PepsiCo_FSA_model.xlsx`: the linked analysis model, with integrity checks and charts |
| `data/` | `01_data_extraction.ipynb` and `PepsiCo_FSA_data.xlsx`: extraction, validation against the filings, segment reconciliation and export |
| `framework/` | `project_framework.md`: the question, scope, data rules and analysis approach |

## Status

Complete.
