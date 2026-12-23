# MoonshotScore V2 snapshot of US-listed stocks (11 Dec 2026)

Publisher: [Stock Expert AI](https://www.stockexpertai.com) · Author: Sedat Anak · License: CC BY 4.0 · Version 1.0

This dataset holds the MoonshotScore V2 rating and its five pillar scores for **4,954 US-listed common stocks and ADRs**, captured on 11 Dec 2026. Every row is a derived rating. There are no prices, market caps, P/E ratios or financial statement figures.

**MoonshotScore is an educational research rating, not a buy or sell recommendation.** This is educational content, not investment advice. Past performance does not guarantee future results.

## V1 and V2 are not comparable

The September 2026 dataset, [Stockexpertai/moonshotscore-us-stocks-2026-09](https://huggingface.co/datasets/Stockexpertai/moonshotscore-us-stocks-2026-09) (DOI [10.5281/zenodo.23274464](https://doi.org/10.5281/zenodo.23274464)), holds scores from the retired V1 model. V1 was a 9-signal composite with five bands, including "Avoid". V2 is a different model with five sector-relative pillars and four bands. A V1 score of 70 and a V2 score of 70 measure different things. Don't join the two snapshots to study score changes over time.

## What V2 measures

Each company is scored on five pillars. Each pillar runs from 0 to 100 and is set against **frozen sector norms**, so 50 means the sector's typical company.

| pillar | column | weight | question it asks |
|---|---|---|---|
| Business Quality | `quality` | 22 | Is this a genuinely good business? Margins and returns on capital |
| Financial Safety | `safety` | 18 | Could this blow up? Debt load, interest cover, share-price swings |
| Valuation | `valuation` | 18 | Am I paying a fair price? Price against earnings, cash flow and book value |
| Growth Durability | `growth` | 20 | Is the growth real and likely to last? Revenue, earnings and cash-flow growth, share dilution |
| Momentum | `momentum` | 22 | Is the market already moving on this? Recent price trend |

The weighted pillar z-scores are combined, scaled by data coverage and penalties, clamped to 1–99 and rounded to give `moonshot_score`. A company's score depends only on its own figures and its sector's norms. It never depends on how other stocks did that day, and there is no ranking against peers. When a pillar has no usable data it drops out, the remaining weights are renormalised, and lower coverage pulls the score toward the middle. Full formula, inputs and sector norms: [methodology](https://www.stockexpertai.com/methodology). Engine revision in this snapshot: v4.2.

## Bands

| band | score range | rows |
|---|---|---|
| Exceptional | 80–100 | 288 |
| Strong | 65–79 | 1,289 |
| Fair | 45–64 | 1,578 |
| Weak | below 45 | 1,799 |

Every row's `band` matches its `moonshot_score` under the published cut-offs. The median score is 55.

## Columns

| column | type | meaning |
|---|---|---|
| `ticker` | string | US ticker (unique key) |
| `company` | string | company name |
| `exchange` | string | NASDAQ, NYSE or AMEX as shown on the stock page; empty for 333 rows where the page gives none |
| `sector` | string | sector as shown on the stock page; empty for 50 rows |
| `industry` | string | industry as shown on the stock page |
| `moonshot_score` | integer 0–100 | MoonshotScore V2 |
| `band` | string | Exceptional, Strong, Fair or Weak |
| `quality`, `safety`, `valuation`, `growth`, `momentum` | integer 0–100 | pillar scores; empty when that pillar had no usable data |
| `score_as_of` | date | date of the score shown on the stock page |
| `page_url` | string | canonical stock page, `https://www.stockexpertai.com/stock/<ticker>` |

`stats.json` has counts by band, sector and exchange, plus a sector-by-band table. `datapackage.json` is a Frictionless Data descriptor for the CSV.

## Coverage

- **Universe:** every stock on stockexpertai.com that carried a V2 score on 11 Dec 2026, taken from the site's public stock list (36,844 listings checked). It covers 4,590 common stocks and 364 ADRs. Funds, ETFs, warrants, units, SPACs, preferreds and notes carry no score and are not included.
- **Per-stock fields** come from the site's public research endpoint ([MCP, read-only](https://www.stockexpertai.com/mcp/research)). All 4,954 stocks returned a summary. The score and pillars match the public stock list for every row.
- **Pillar completeness:** 4,895 rows have all five pillars. In 59 rows one or two pillars were not rated (quality 48, growth 42, valuation 39). Their scores are still published on the site.
- **Score dates:** 3,499 scores are dated 8–11 Dec 2026, 852 are dated 1–7 Dec and 603 date from 14–30 Nov. Scores refresh when a company's inputs change.
- **Sectors:** Healthcare 965, Financial Services 817, Technology 714, Industrials 661, Consumer Cyclical 461, Basic Materials 275, Energy 239, Real Estate 237, Communication Services 219, Consumer Defensive 212, Utilities 104, not given 50. The sector labels are FMP's profile sectors, with the GICS corrections described in the methodology.

## Limits

- One capture date. It does not show how scores have changed, and it says nothing about future returns.
- Sector norms are frozen (built from July 2019 to October 2026 month-ends) and rebuilt each January. Snapshots taken after a rebuild may shift.
- Small and thinly covered companies have more missing inputs, so their scores sit closer to the middle.
- Underlying figures come from Financial Modeling Prep. This dataset contains only Stock Expert AI's derived ratings and labels.
- This is an educational rating, not a buy or sell recommendation, and not investment advice. Stock Expert AI is not a registered investment adviser.

## Related data

- MoonshotScore V1 snapshot, Sep 2026 (retired model, not comparable): [Hugging Face](https://huggingface.co/datasets/Stockexpertai/moonshotscore-us-stocks-2026-09) · [Zenodo DOI 10.5281/zenodo.23274464](https://doi.org/10.5281/zenodo.23274464)
- What US share prices assume, implied free-cash-flow growth against the five-year record: [Kaggle](https://www.kaggle.com/datasets/stockexpertai/us-share-prices-implied-growth-vs-record)
- Methodology: https://www.stockexpertai.com/methodology

## Citation

The method and this snapshot are described in a working paper: Anak, S. (2026). *MoonshotScore V2: Method and an Open Snapshot of Sector-relative Ratings for 4,954 US-listed Stocks (December 2026)*. SSRN. https://doi.org/10.2139/ssrn.7813339

To cite the data file itself:

Anak, S. (2026). *MoonshotScore V2 snapshot of US-listed stocks, 11 December 2026* (Version 1.0) [Data set]. Stock Expert AI. https://www.stockexpertai.com/methodology

```bibtex
@dataset{anak_2026_moonshotscore_v2_dec,
  author    = {Anak, Sedat},
  title     = {MoonshotScore V2 snapshot of US-listed stocks, 11 December 2026},
  year      = {2026},
  version   = {1.0},
  publisher = {Stock Expert AI},
  url       = {https://www.stockexpertai.com/methodology},
  note      = {CC BY 4.0. Educational rating, not a buy or sell recommendation.}
}
```


## Mirrors

- Hugging Face: https://huggingface.co/datasets/Stockexpertai/moonshotscore-us-stocks
- Kaggle: https://www.kaggle.com/datasets/stockexpertai/moonshotscore-v2-ratings-4954-us-stocks
