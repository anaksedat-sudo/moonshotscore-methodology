# MoonshotScore Methodology

The public specification of **MoonshotScore**, the 0–100 rating that [Stock Expert AI](https://www.stockexpertai.com) publishes for US-listed stocks.

This repository documents how the score is built, how it is banded, what data it uses and what it cannot tell you. It contains documentation only — no vendor market data and no company-level scores.

- Live methodology: https://www.stockexpertai.com/methodology
- Technical appendix (generated from the engine constants): https://www.stockexpertai.com/moonshot-methodology#technical-appendix
- Pricing and free-tier limits: https://www.stockexpertai.com/pricing
- Working paper (SSRN, December 2026): https://doi.org/10.2139/ssrn.7813339
- Open dataset, current model (CC BY 4.0): https://doi.org/10.57967/hf/12366

> This is educational content, not investment advice. Past performance does not guarantee future results.

## What MoonshotScore is

MoonshotScore rates an eligible US-listed company from 0 to 100 against **frozen sector norms**, using five pillars: business quality, financial safety, valuation, growth durability and momentum. On each pillar, 50 is the sector's typical company. It is an analytical summary of reported data, not a forecast and not a probability of future returns.

Current model: **MoonshotScore v4.2**; earlier versions 1 and 2 are retired. The working paper and the dataset folder use the name "V2" for this same five-pillar model (engine v4.2). The retired V1 nine-signal model is documented in [METHODOLOGY.md](METHODOLOGY.md#historical-v1-model-retired) for archived records only. The earlier engine v3.4 specification (peer-ranked, weights 26/20/18/16/12) is archived in [docs/history/METHODOLOGY-v3.4.md](docs/history/METHODOLOGY-v3.4.md).

## The five pillars

| Pillar | Question it answers | Weight (of 100) |
|---|---|---|
| Business Quality | Is this a genuinely good business? | 22 |
| Financial Safety | Could this blow up? | 18 |
| Valuation | Am I paying a fair price? | 18 |
| Growth Durability | Is the growth real and likely to last? | 20 |
| Momentum | Is the market already moving on this? | 22 |

Weights sum to 100. The formula divides by the weights of the pillars actually present, so a pillar without data drops out and the rest are rescaled; it is never counted as zero. The input metrics of each pillar are listed in [METHODOLOGY.md](METHODOLOGY.md).

## How the score is computed (summary)

1. **Frozen sector norms.** Each input metric is placed against five frozen points of its sector's distribution (5/25/50/75/95%, built from July 2019 to October 2026 month-ends, rebuilt each January) and read as a z value, clipped at ±3. A sector with fewer than 8 readings a month uses the all-stock norm.
2. **Pillars.** A pillar's z is the average of its available metric z values; it is displayed as 50 + 20 × z.
3. **Guards.** A positive Valuation reading is halved when ROIC or free-cash-flow yield is negative (value-trap guard); a positive Growth reading is cut to 40% when net margin is negative.
4. **Fragility penalties.** Altman Z distress/grey zone (outside financials, real estate and utilities), profit not backed by operating cash flow, and losses combined with negative retained earnings or cash burn are subtracted.
5. **Headline.**
   `score = 55.6596 + 36.5579 × √coverage × (Σ (weight ÷ weights present) × pillar z − 0.15 × penalty amounts)`,
   clamped to 1–99 and rounded to a whole number. There is no ranking against other stocks, so a company typical on every pillar scores about 56 and thin data draws the score toward 56.

Full rules, caps and penalty formulas: [METHODOLOGY.md](METHODOLOGY.md).

## Score bands

| Band | Range |
|---|---|
| Exceptional | 80–100 |
| Strong | 65–79 |
| Fair | 45–64 |
| Weak | below 45 |

Bands do not hold a fixed share of companies; each score depends only on the company's own figures and its sector norms. The five pillar values shown on stock pages explain the headline; averaging them does not reproduce it.

## Dual-Channel principle: numbers from data, words from AI

Every figure on Stock Expert AI comes from licensed market data and is rendered as received. AI models write the explanatory text only; they never produce or alter a number. MoonshotScore itself is computed by deterministic code, not by a language model.

- Primary data: Financial Modeling Prep (FMP).
- When FMP has no figure for a ticker, a stored price or fundamental can come from a fallback provider (per the site's Data Sources page, which does not name it); the live quote and the screener grid are FMP only.
- SEC EDGAR: filing links and company identity only, never figures.
- News: page context only; news does not feed the score.

## Universe

Common stocks and ordinary ADRs on NASDAQ, NYSE and AMEX. OTC listings, funds, ETFs, warrants, units, SPACs, preferred shares and notes carry no score. A company without a usable current result has no current score; an archived V1 value is never substituted.

## Update cadence

The scoring job starts daily at 10:15 UTC and scores the most recent completed US trading session, so they move on US trading days. Each score carries its computation date; a newer price does not mean the score has refreshed, and a failed update leaves the previous dated score in place.

## Limitations

- MoonshotScore summarizes reported data; it does not predict prices or returns.
- Figures are taken from the provider as received and are not re-verified against a second source.
- Thinly covered companies are drawn toward 56 by design.
- The only forward check published so far is a single one-month window ([BACKTEST.md](BACKTEST.md)); it is not evidence of persistent outperformance.

## Open data

- *MoonshotScore snapshot of 3,638 US-listed stocks (26 Sep 2026) and a one-month score-band test* (the Zenodo record describes the score as "a composite of 9 signals" with an Avoid band, i.e. the retired V1 model) — Zenodo, CC BY 4.0, https://doi.org/10.5281/zenodo.23274464
- *Aggregate frequencies and coverage counts for a historical MoonshotScore snapshot (29 August 2026)* — Zenodo, CC BY 4.0, https://doi.org/10.5281/zenodo.22728643

Both releases publish derived scores and aggregates only, not raw vendor data.

## Datasets

Versioned open datasets kept in this repository (CC BY 4.0, derived metrics only):

- [`datasets/moonshotscore-v2/`](datasets/moonshotscore-v2/) — *MoonshotScore snapshot (engine v4.2; folder name kept as `moonshotscore-v2` for existing links)* for 4,954 US-listed stocks (score, band, five sector-relative pillars; captured 2026-12-11). Ratings only. Mirrors: [Hugging Face](https://huggingface.co/datasets/Stockexpertai/moonshotscore-us-stocks) · [Kaggle](https://www.kaggle.com/datasets/stockexpertai/moonshotscore-v2-ratings-4954-us-stocks) · [Explore it in a browser (Hugging Face Space)](https://huggingface.co/spaces/Stockexpertai/stock-expert-ai-research)
- [`datasets/implied-growth/`](datasets/implied-growth/) — *What US share prices assume: implied free-cash-flow growth vs five-year record* for 200 large US companies (reverse DCF, data date 2026-12-09; second version, corrected 26 December 2026). CSV + [Frictionless `datapackage.json`](datasets/implied-growth/datapackage.json). Live table: https://www.stockexpertai.com/valuation/implied-growth · Q4 2026 report: https://www.stockexpertai.com/reports/implied-growth-q4-2026

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/anaksedat-sudo/moonshotscore-methodology/blob/main/notebooks/explore-us-stock-scores.ipynb) Example notebook: [`notebooks/explore-us-stock-scores.ipynb`](notebooks/explore-us-stock-scores.ipynb) loads both CSVs with pandas and walks through score distribution, sectors, bands, the implied-growth gap and a join of the two files. Runs in Google Colab with one click, no setup.

Archived with a DOI on [Zenodo](https://doi.org/10.5281/zenodo.25102063) (always the newest version). The same files are mirrored on [Kaggle](https://www.kaggle.com/datasets/stockexpertai/us-share-prices-implied-growth-vs-record) and [Hugging Face](https://huggingface.co/datasets/Stockexpertai/us-implied-growth-vs-record); all our open datasets are grouped in this [Hugging Face collection](https://huggingface.co/collections/Stockexpertai/us-stock-valuation-open-data-stock-expert-ai).

## Use it from an AI assistant (MCP)

The scores are also served live by a public, read-only [Model Context Protocol](https://modelcontextprotocol.io) endpoint, no key needed: `https://www.stockexpertai.com/mcp/research` (Streamable HTTP). Five tools: stock summary, compare 2–4 stocks, ranked screens, earnings dates, ticker search. Description in [`mcp/`](mcp/) ([`server.json`](mcp/server.json), [tool list snapshot](mcp/tools-snapshot.json)).

## Citing

See [CITATION.cff](CITATION.cff). Machine-readable metadata is also in [`codemeta.json`](codemeta.json) and [`.zenodo.json`](.zenodo.json).

- The method, and the December 2026 snapshot as the paper describes it: Anak, S. (2026). *MoonshotScore V2: Method and an Open Snapshot of Sector-relative Ratings for 4,954 US-listed Stocks (December 2026)*. SSRN. https://doi.org/10.2139/ssrn.7813339
- The scores themselves: Anak, S. (2026). *MoonshotScore snapshot of 4,954 US-listed stocks* (11 Dec 2026) [Data set]. Stock Expert AI. https://doi.org/10.57967/hf/12366
- The current rules, which can change after the paper: Stock Expert AI (2026). *MoonshotScore Methodology*. https://www.stockexpertai.com/methodology

## Corrections

Report errors to sedat@stockexpertai.com. Corrections to the methodology are logged on the site.

## License

Documentation in this repository is licensed under [CC BY 4.0](LICENSE). "MoonshotScore" and "Stock Expert AI" are names of Stock Expert AI.

---

This is educational content, not investment advice. Past performance does not guarantee future results.

Permanently archived by [Software Heritage](https://archive.softwareheritage.org/browse/origin/?origin_url=https://github.com/anaksedat-sudo/moonshotscore-methodology) (snapshot `swh:1:snp:2d0dfe6754e8c5071123585bfffd58c0c37ca486`, 11 Dec 2026).

- Q4 2026 chart pack (5 figures, CC BY 4.0): https://doi.org/10.6084/m9.figshare.35305336
- Kaggle mirrors with DOI: implied growth https://doi.org/10.34740/kaggle/dsv/23924440 · MoonshotScore snapshot https://doi.org/10.34740/kaggle/dsv/23933196
- Archive copies: Internet Archive (report PDF + data + charts) https://archive.org/details/stockexpertai-q4-2026-implied-growth-report · Harvard Dataverse (under review) https://doi.org/10.7910/DVN/IW68OE

## Use the scores from AI assistants
Free read-only MCP server: https://www.stockexpertai.com/mcp/research — listed in the Gemini CLI extensions gallery (https://geminicli.com/extensions/, "stockexpertai-research") and the Grok Build Directory (https://grok-build.directory/plugins/stock-expert-ai-research). Postman examples: https://www.postman.com/aistockexpert-6983578/stock-expert-ai-research-api
