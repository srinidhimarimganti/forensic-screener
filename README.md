# Forensic Screener: Beneish M-Score on Indian Companies

A small Python project testing whether the Beneish M-score can spot accounting manipulation *before* a company's problems became public.

## Summary

I scored 8 Indian companies (4 that later ran into accounting or governance trouble, 4 clean large caps) using only financial years **before** the trouble was public. At the standard cutoff (-1.78), the model flagged Satyam in both years and flagged no clean company. At a stricter cutoff (-2.22), all four troubled companies were flagged in at least one year, at the cost of one false positive (Titan). It is a small case study, not a statistical test, and the limitations section matters as much as the results.

## Question

Can a standard forensic model, run on public financials, show warning signs in the years before a company's problems came out?

## Companies and years

Each company has 3 fiscal years of data, which gives 2 M-scores per company (16 in total).

| Troubled | Years used | Problem became public | Clean comparison | Years used |
|---|---|---|---|---|
| Satyam Computer Services | Mar-06 to Mar-08 | Jan 2009 | Infosys | Mar-24 to Mar-26 |
| Gitanjali Gems | Mar-14 to Mar-16 | Early 2018 | Titan Company | Mar-24 to Mar-26 |
| Coffee Day Enterprises | Mar-17 to Mar-19 | Jul 2019 | Nestle India | Dec-20 to Dec-22 |
| Cox & Kings | Mar-16 to Mar-18 | Jun 2019 | Hindustan Unilever | Mar-23 to Mar-25 |

Gitanjali uses Mar-14 to Mar-16 because Mar-17 operating cash flow is missing in the source. Cox & Kings uses Mar-16 to Mar-18 because Mar-19 costs are lumped into one line, so COGS and SG&A cannot be split, and Mar-16 is the earliest year with a comparable business structure.

## Method

- Beneish M-score (8-variable): DSRI, GMI, AQI, SGI, DEPI, SGAI, LVGI, TATA.
- TATA uses end-of-year total assets. I chose this before looking at results.
- Main cutoff: **-1.78**. Sensitivity cutoff: **-2.22**. Bands: above -1.78 = higher risk, between -2.22 and -1.78 = watchlist, below = lower risk.
- Financials come from Screener.in exports, cleaned into `data.xlsx`. I have not independently checked them against annual reports.

## Results

| Company | Year | M-score | Band |
|---|---|---|---|
| Nestle India | Dec-22 | -2.481 | Lower risk |
| Nestle India | Dec-21 | -2.487 | Lower risk |
| Hindustan Unilever | Mar-25 | -2.343 | Lower risk |
| Hindustan Unilever | Mar-24 | -2.883 | Lower risk |
| Infosys | Mar-26 | -2.544 | Lower risk |
| Infosys | Mar-25 | -2.772 | Lower risk |
| Titan Company | Mar-26 | -2.413 | Lower risk |
| Titan Company | Mar-25 | -2.055 | Watchlist |
| Satyam | Mar-08 | -1.735 | Higher risk |
| Satyam | Mar-07 | -1.683 | Higher risk |
| Gitanjali Gems | Mar-16 | -1.892 | Watchlist |
| Gitanjali Gems | Mar-15 | -2.590 | Lower risk |
| Coffee Day | Mar-19 | -2.165 | Watchlist |
| Coffee Day | Mar-18 | -2.275 | Lower risk |
| Cox & Kings | Mar-18 | -1.799 | Watchlist |
| Cox & Kings | Mar-17 | -2.154 | Watchlist |

| Cutoff | Troubled flagged | Clean flagged |
|---|---|---|
| -1.78 | 2 of 8 company-years (1 of 4 companies) | 0 of 8 |
| -2.22 | 6 of 8 company-years (4 of 4 companies) | 1 of 8 (Titan, 1 of 4 companies) |

## What I found

- **Satyam was flagged in both years**, driven mainly by rising asset-quality and sales-growth indices (AQI 1.47 and SGI 1.31 in Mar-08) and profit running ahead of cash flow (TATA positive).
- **Cox & Kings narrowly missed** the main cutoff in Mar-18 (-1.799). Its profit was far above its operating cash flow (TATA 0.104) and receivables kept growing faster than sales (DSRI about 1.37).
- **Gitanjali Mar-16 (-1.892)** was driven by a depreciation index of 3.67 and a sharp margin decline (GMI 1.78). The depreciation jump follows a large rise in net block, which may just be new assets, so I would not read it as proof of manipulation.
- **Coffee Day was not flagged at the main cutoff.** That is expected: its trouble was debt and money moved out of the group, which the M-score is not designed to detect.
- **Titan Mar-25 is the one false positive at -2.22.** Operating cash flow was negative while profit was positive, which pushes TATA up. I suspect inventory build-up but have not checked the annual report.

## Limitations

- **Tiny sample.** 4 companies per group. This is a case study, not evidence that the model works in general.
- **Hindsight bias.** I picked the troubled companies because I knew they failed, and the clean ones are large, stable names. That makes the test easier than a real screening exercise.
- **Proxies for three inputs.** Screener does not report current assets, current liabilities or long-term debt as such. I used receivables + inventory + cash, "Other Liabilities", and total borrowings. AQI in particular is only a rough version.
- **COGS is built, not reported.** For IT services (Satyam, Infosys) I included employee cost in COGS. Each company is only compared with itself, so this is consistent within a company, but it is a judgement call.
- **Net profit stands in for income from continuing operations**, so one-off items distort TATA.
- **Results depend on method choices.** Cox & Kings flips from "not flagged" to "flagged" if TATA is scaled by average assets instead of end-of-year assets.
- Data comes from Screener.in and is not checked against annual reports.

## Files

- `forensic_screener.ipynb`: the code
- `data.xlsx`: cleaned inputs (12 line items, 3 years per company)
- `Beneish_Screener_Results.xlsx`: output table with all eight indices per company-year

## How to run

Install `pandas` and `openpyxl`, keep `data.xlsx` in the same folder as the notebook, and run all cells. The results file is written to the same folder.
