# What US share prices assume: implied free-cash-flow growth vs five-year record

An open table of **200 large US-listed companies**. For each one it shows the yearly free-cash-flow growth over the next ten years that today's market value implies (a reverse discounted-cash-flow), next to the growth the company actually delivered over its last five fiscal years, and the gap between the two.

- **Data date:** 2026-12-09
- **Version:** second, corrected 26 December 2026
- **Rows:** 200 companies, 11 sectors
- **File:** [`implied-growth-2026-12-09.csv`](implied-growth-2026-12-09.csv) (UTF-8, comma-separated, header row)
- **Schema:** [`datapackage.json`](datapackage.json) ([Frictionless Data](https://specs.frictionlessdata.io/data-package/) Tabular Data Package)
- **Licence:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Publisher:** [Stock Expert AI](https://www.stockexpertai.com)

The file holds derived metrics only. It contains no raw price or financial-statement series from any data vendor.

> This is educational content, not investment advice. Past performance does not guarantee future results.

## Where else it lives

- Canonical source (live, updating table): https://www.stockexpertai.com/valuation/implied-growth
- Q4 2026 report built on this data: https://www.stockexpertai.com/reports/implied-growth-q4-2026
- Kaggle mirror: https://www.kaggle.com/datasets/stockexpertai/us-share-prices-implied-growth-vs-record
- Valuation method: https://www.stockexpertai.com/valuation-methodology

**Also available on:** [Kaggle](https://www.kaggle.com/datasets/stockexpertai/us-share-prices-implied-growth-vs-record) · [Hugging Face](https://huggingface.co/datasets/Stockexpertai/us-implied-growth-vs-record). All copies hold the same snapshot; the site table above is the canonical source.

This folder is the versioned copy. Each snapshot is a separate dated file and a matching GitHub release tag (`dataset-implied-growth-YYYY-MM-DD`).

## Columns

| Column | Type | Meaning |
|---|---|---|
| `company` | string | Company name |
| `ticker` | string | US ticker symbol |
| `sector` | string | Sector |
| `price_asks_for_pct_a_year_10y` | number | Implied yearly free-cash-flow growth over the next ten years, % a year |
| `delivered_pct_a_year` | number | Compound yearly growth of annual free cash flow over the delivered record, % a year |
| `delivered_years` | integer | Fiscal years in the delivered record (five in this snapshot) |
| `gap_pts` | number | `price_asks_for_pct_a_year_10y` minus `delivered_pct_a_year`, percentage points. Positive: the price asks for more than the record |
| `moonshot_score` | integer | Stock Expert AI's 0–100 MoonshotScore, an educational research rating (not a buy or sell recommendation). Method: [README](../../README.md) |
| `data_date` | date | Date the row's figures were calculated |
| `company_page` | URL | The company's page on stockexpertai.com |

## Method (summary)

- Reverse DCF solved for the ten-year growth rate that makes the cash flows add up to the market value.
- Discount rate 10%; growth of 3% a year after year ten.
- Starting cash flow: the last twelve months where four quarters are reported, otherwise the last fiscal year.
- Market value as shown on the company's page on the data date.
- Delivered growth: compound yearly growth of annual free cash flow over the last five fiscal years (or fewer where fewer are reported).
- Source figures from Financial Modeling Prep. Each row keeps the figures first calculated for its data date.

Full method: https://www.stockexpertai.com/valuation-methodology

## Limits

- A reverse DCF says what a price assumes, not what will happen. It is not a price target.
- Net cash or debt, share buybacks and dilution are not adjusted separately.
- One discount rate is used for every company.

## How to cite

> Stock Expert AI (2026). *What US share prices assume: implied free-cash-flow growth vs five-year record (200 large US companies)*, data as of 2026-12-09. CC BY 4.0. https://github.com/anaksedat-sudo/moonshotscore-methodology/tree/main/datasets/implied-growth

BibTeX:

```bibtex
@misc{stockexpertai_implied_growth_20261209,
  author       = {{Stock Expert AI}},
  title        = {What US share prices assume: implied free-cash-flow growth vs five-year record (200 large US companies)},
  year         = {2026},
  note         = {Data as of 2026-12-09. CC BY 4.0},
  howpublished = {\url{https://github.com/anaksedat-sudo/moonshotscore-methodology/tree/main/datasets/implied-growth}},
  url          = {https://www.stockexpertai.com/valuation/implied-growth}
}
```

## Licence

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt the data for any purpose, including commercially, if you give credit.

Credit line: **"Data: Stock Expert AI, Implied growth vs record (https://www.stockexpertai.com/valuation/implied-growth), CC BY 4.0."**

## Correction, 26 December 2026

Eight of the 204 rows in the first version were wrong: four are taken out, four carry other figures. 94 of 200 prices ask for more growth than the company delivered, first printed as 97 of 204.

- Taken out: Enel Chile (ENIC), FEMSA (FMX) and Rentokil (RTO), which changed the currency they report in, so two currencies had been compared; Charles Schwab (SCHW), where a quarter missing from the data had been counted as zero.
- Rio Tinto Group (RIO): the price asks for 12.1% a year, not 0.3%.
- Western Midstream Partners, LP (WES): the price asks for 3.9% a year, not 39.9%.
- Realty Income Corporation (O): the price asks for 2.5% a year, not 11.0%; delivered 28.4%, not 29.3%.
- Trimble Inc. (TRMB): the price asks for 3.9% a year, not 8.6%; delivered -10.1%, not -26.4%.
- The other 196 rows are the same, byte for byte. The data date stays 2026-12-09.
- The page of the report lists every changed row: https://www.stockexpertai.com/reports/implied-growth-q4-2026

Report errors to sedat@stockexpertai.com.

---

This is educational content, not investment advice. Past performance does not guarantee future results.
