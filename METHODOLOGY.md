# MoonshotScore v4.2 — Specification

## Changes

- **11 Dec 2026:** Updated to engine v4.2 as published on the site; v3.4 text kept in [docs/history/METHODOLOGY-v3.4.md](docs/history/METHODOLOGY-v3.4.md).
  - Weights changed from 26/20/18/16/12 (sum 92) to 22/18/18/20/22 (sum 100).
  - Same-day peer ranking and the size factor are gone. Each company is now read against **frozen sector norms**, so one company never moves another company's score.
  - The headline is now a closed formula, clamped to 1–99 and rounded to a whole number (it was a shrunk percentile to 1 decimal).
  - The input lists of all five pillars are shorter (see section 2).

Source of truth: the live pages https://www.stockexpertai.com/methodology (markdown feed https://www.stockexpertai.com/methodology.md, last updated 2026-11-27) and the technical appendix https://www.stockexpertai.com/moonshot-methodology#technical-appendix ("Technical appendix — MoonshotScore v4.2", which the site says is generated from the scoring engine's constants). This file restates those pages as of 11 Dec 2026. If it and the live pages ever differ, the live pages win; please open an issue.

The current model is MoonshotScore v4.2; earlier versions 1 and 2 are retired and do not describe the current score.

A citable description of this model and its December 2026 snapshot is on SSRN: Anak, S. (2026), https://doi.org/10.2139/ssrn.7813339. The paper calls the model "V2"; it is the same five-pillar model, engine v4.2.

> This is educational content, not investment advice. Past performance does not guarantee future results.

## 1. Scored universe

- Listing on NASDAQ, NYSE or AMEX. OTC listings are outside the scheduled universe.
- Active stored common equity or ordinary ADR, plus unclassified listings with no evidence that they are a non-equity instrument. US-listed foreign companies are included.
- Funds, ETFs, warrants, units, SPACs, preferred shares, notes and other debt instruments carry no score.
- A company without a usable result has no current score. An archived V1 value is never substituted.
- A company is scored from its own figures and its sector norms only, so one company never moves another company's score.

## 2. Pillars, weights and inputs

| Pillar | Weight (of 100) | Inputs |
|---|---|---|
| Business Quality | 22 | operating margin, free cash flow margin, return on assets, return on equity |
| Financial Safety | 18 | net debt/EBITDA (lower is better), interest cover, beta (lower is better), 3-month price volatility (lower is better) |
| Valuation | 18 | earnings yield, FCF yield, EBITDA/enterprise value, book value/price |
| Growth Durability | 20 | revenue growth, EPS growth and FCF growth (last twelve months against the twelve before), dilution (lower is better) |
| Momentum | 22 | 12-month and 6-month price change, price against the 52-week high |

A pillar with no data drops out and the other weights are rescaled; it is not counted as zero.

Sector exclusions and adjustments:

- Financial Services leaves out net debt/EBITDA, interest cover and EBITDA/enterprise value.
- Real Estate leaves out earnings yield.
- Energy and Basic Materials use three-fiscal-year averages for margins, returns, growth and valuation. A company without three years keeps those metrics missing.

## 3. Sector norms and sector source

- **Norms.** Each metric has five frozen points of its sector's distribution: the 5%, 25%, 50%, 75% and 95% points, built from July 2019 to October 2026 month-ends. The norms are rebuilt each January.
- **Minimum peer group.** A sector with fewer than 8 readings a month for a metric uses the all-stock norm for that metric.
- **Sector source.** The sector Financial Modeling Prep (FMP) reports in the company profile, corrected where it disagrees with GICS for three industries: education ranks with Consumer Cyclical, packaging with Basic Materials, and mortgage REITs with Financial Services. A company with no sector keeps its own label rather than being merged with other unclassified companies.

## 4. Transformations

| Stage | Rule (as published) |
|---|---|
| Standardization | z is read piecewise-linearly through the five norm points (−1.645, −0.674, 0, +0.674, +1.645), clipped to ±3. Lower-is-better metrics reverse sign. |
| Pillars | A pillar's z is the average of its available metric z values. Its displayed value is 50 + 20 × z, so 50 is the sector's typical company and higher is always better for the stock. |
| Guards | A positive Valuation z is multiplied by 0.5 after a negative ROIC or FCF yield (value-trap guard). A positive Growth z is multiplied by 0.4 after a negative net margin. |
| Headline | score = 55.6596 + 36.5579 × √coverage × (Σ (weight ÷ weights present) × pillar z − 0.15 × penalty amounts), clamped to 1–99 and rounded to a whole number. No ranking against other stocks. |

Consequences stated on the site:

- A company typical on all five pillars does not score 50. Its score starts at 56, and each pillar above or below 50 adds or takes points from there.
- Thin data draws the score toward 56.
- The five displayed pillars explain the score; averaging them does not reproduce the headline.

## 5. Missing and negative values

- Blank, None and non-finite provider values become null, never zero.
- A missing metric is left out of its pillar average. A pillar with no usable metric drops out and the remaining weights are rescaled.
- Coverage is the weighted share of usable metrics. Every pillar contribution and penalty is multiplied by √coverage.
- A negative net debt/EBITDA (net cash) is treated as missing.
- EV/EBITDA and price/book must be positive before they are inverted; zero or negative values are treated as missing.
- Free cash flow margin needs positive revenue, otherwise it is missing; it is capped at ±1.
- Negative earnings yield, FCF yield, margins and growth rates stay observations: they lower the pillar and can trigger the value-trap, growth and fragility rules.

## 6. Subtractive fragility penalties

Points subtracted = 36.5579 × √coverage × 0.15 × the amount below.

| Trigger | Amount (z units) |
|---|---|
| Altman Z below 1.1 (except Financial Services, Real Estate and Utilities) | (1.8 − 1.1) × 0.2 + (1.1 − max(Z, −1)) × 0.9 |
| Altman Z from 1.1 to below 1.8 (same exceptions) | (1.8 − Z) × 0.2 |
| Positive net margin with income quality below 0.8 (except Financial Services) | (0.8 − max(income quality, −1)) × 0.6 |
| Negative retained earnings and negative net margin | 1.2 + min(\|net margin\|, 1) × 0.8 |
| Otherwise, negative net margin and negative FCF yield | 0.8 + min(\|net margin\|, 1) × 0.6 |

## 7. Mechanical worked example (from the technical appendix)

A company with full coverage sits exactly at its sector norms on four pillars (z = 0, each pillar 50) and one z above the norm on Business Quality (pillar 70). Quality adds 36.5579 × √1 × 22/100 × 1 = 8.04 points to the base 55.6596, so the score is 64. This demonstrates the engine mechanics; it is not a company score or market-data claim.

## 8. Bands

Exceptional 80–100 · Strong 65–79 · Fair 45–64 · Weak below 45.

The bands are unchanged from the previous engine revision. Past scores are not recalculated: each dated score keeps the engine revision that computed it. The "Avoid" label was retired on 7 Sep 2026; a score that once read Avoid now reads Weak.

## 9. Data sources

| Source | Role |
|---|---|
| Financial Modeling Prep (FMP) | Primary: quotes, market cap, fundamentals, financial statements, analyst ratings, insider transactions and technical indicators |
| SEC EDGAR | Reference only: filing links and company identity (legal name, address); no figures |
| News providers | Page context only; news does not feed the score (it was a factor only in the retired V1 model) |

The site's [Data Sources](https://www.stockexpertai.com/data-sources) page adds that when FMP has no figure for a ticker, a stored price or fundamental can come from a fallback provider; the live quote on a stock page and the screener grid are FMP only. The page does not name the fallback provider.

Stock pages also show the Piotroski F-Score and Altman Z-Score as separate screens read from FMP's stored financial scores. They are displayed beside the score; the site describes them as screens, not forecasts.

## 10. Update frequency

The scoring job starts daily at 10:15 UTC, after the overnight FMP data refresh, and scores the most recent completed US trading session, so scores move on US trading days. Each score shows its computation date; a newer price does not mean the score has refreshed. A failed run leaves the previous dated score in place.

## 11. What the live pages do not specify

These points are not stated on the live methodology or technical appendix, so this file does not state them either:

- The numeric values of the frozen sector norms.
- The per-metric weights used to compute coverage ("weighted share of usable metrics").
- How the constants 55.6596 and 36.5579 were derived.
- Exact definitions or look-back windows for "income quality", "dilution", beta and 3-month price volatility.
- Any minimum market capitalization (the earlier v3.4 text required a positive reported market cap; the v4.2 pages do not mention it).

## 12. Limitations

MoonshotScore is an analytical signal, not a prediction, a return forecast, a price target or a buy or sell signal. Scores reflect the data used in the dated calculation. Figures are taken from the provider and are not independently re-verified against a second source. The site's performance evidence is on https://www.stockexpertai.com/score-track-record.

## Historical V1 model (retired)

Kept only to explain archived records; never used as a fallback when a current score is unavailable. V1 combined nine signals with fixed weights: Revenue Growth 20%, Gross Margin 10%, Operating Leverage 10% (a proxy computed from revenue growth, so revenue growth effectively drove 30%), Cash Runway 10%, R&D Intensity 10%, Insider Activity 15%, Trading Liquidity 5% (a liquidity measure, not short interest), Price Momentum 10% (1-, 3- and 6-month windows), News Sentiment 10%. V1 letter grades on archived records: A+ 80–100, A 70–79, B+ 60–69, B 50–59, C 40–49, D 30–39, F below 30. The site states that any description of MoonshotScore as nine signals refers to this retired model.

---

This is educational content, not investment advice. Past performance does not guarantee future results.
