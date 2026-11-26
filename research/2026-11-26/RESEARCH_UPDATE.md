# Vertiv | Power and thermal infrastructure equity research

**Research update | 26 November 2026 | Historical market close: 25 November 2026**

An independent equity research case study evaluating the conversion of data-centre infrastructure demand into sustainable operating profit and free cash flow, and the valuation investors pay for that growth.

## Executive assessment

The October report's HOLD rating and $240 target are historical, not a current rating. Its blended 12-month value mixed a $179.91 DCF with a $329.41 earnings cross-check; this large divergence needs an explicit investment-committee decision rather than a cosmetic average. Since then, both price and operating guidance have changed materially. The UIG acquisition closed on 27 October, earlier than the original model's 31 December assumption. The new lower share price increases the need to re-underwrite the thesis, but stale DCF or price-target upside is not a refreshed investment recommendation. Higher operating guidance does not automatically resolve cash-quality risk: customer deposits, inventory and capex need to be separated from recurring cash generation. New acquisition cash and contingent consideration must be incorporated without double counting cash paid in FCFF and the enterprise-to-equity bridge.

## Reproducible diagnostics

All values use the units embedded in their labels (pence, millions, billions, dollars or percentages). Calculations are generated from [inputs.json](inputs.json) by [model.mjs](model.mjs); [results.json](results.json) preserves machine-readable full precision. Historic inputs are explicitly distinguished from newly reported observations.

| Diagnostic | Value |
|---|---:|
| historical weighted target | 239.71 |
| price change pct | -28.5897 |
| fy26 revenue mid m | 14,650 |
| fy26 revenue revision pct | 4.6429 |
| fy26 adj ebit mid m | 3,515 |
| fy26 adj ebit revision pct | 5.7143 |
| fy26 adj eps mid | 7.15 |
| fy26 adj eps revision pct | 6.7164 |
| fy26 adj fcf mid m | 2,700 |
| q3 adj ebit margin pct | 25.2029 |
| q3 adj fcf to ocf pct | 82.1159 |
| historical reference forward pe | 36.2358 |
| new price fy26 guidance pe | 24.2476 |
| stale target gap pct | 38.4323 |
| stale dcf 12m gap pct | 3.7723 |

The earnings multiple below is a price/management-guidance diagnostic, not a peer-derived fair value. The 12-month historical DCF and target are stale and shown only to quantify the change in reference price. Guidance is not realised earnings.

| Illustrative forward P/E | Required EPS at $173.37 | Growth vs FY26 guidance midpoint |
|---:|---:|---:|
| 20x | $8.67 | 21.2% |
| 25x | $6.93 | -3.0% |
| 30x | $5.78 | -19.2% |

## Underwriting decision and remaining work

Load the Q3 10-Q and acquisition-related filing; reconcile year-to-date cash, deposit liabilities and working capital; separate consolidated growth and acquired results; update share counts, debt, cash, WACC, acquisition accounting and cash-payment timing; rebuild downside cases and solve reverse DCF against a dated, verified enterprise value. Replace the historical target only after independent recalculation.

## Evidence register

| ID | Date | Source | Link | Coverage |
|---|---|---|---|---|
| HIST | 10 Oct 2026 | Original report | [Source](../../versions/original/VRT_Equity_Research_Report.md) | Historical price, target, forecasts, valuation weights; not independently recalculated |
| VRT1 | 28 Oct 2026 | SEC filed earnings release | [Source](https://www.sec.gov/Archives/edgar/data/1674101/000162828026067707/q32026exhibit991vrt10282026.htm) | Q3 actuals and FY26 guidance ranges |
| VRT2 | 27 Oct 2026 | Vertiv closing announcement | [Source](https://www.vertiv.com/en-anz/about/news-and-events/news-releases/2026/vertiv-completes-acquisition-of-utilityinnovation-group/) | UIG closing date and upfront cash |
| VRT3 | 2 Sep 2026 | Vertiv deal announcement | [Source](https://www.vertiv.com/en-us/about/news-and-events/corporate-news/2026/vertiv-announces-agreement-to-acquire-utilityinnovation-group-to-accelerate-time-to-power-for-ai-data-centers/) | Contingent consideration maximum |
| PX1 | 25 Nov 2026 | FT historical prices | [Source](https://markets.ft.markitdigital.com/data/equities/tearsheet/historical?s=VRT%3ANYQ) | Regular session close |
| PX2 | 25 Nov 2026 | YCharts closing-price history | [Source](https://ycharts.com/companies/VRT/price) | Close cross-check |

## Coverage and acceptance

This is a bounded source-verified update, not a completed forensic audit or refreshed investment recommendation. Original binary PDF, XLSX, PPTX and DOCX files were inventoried but the connected GitHub file/blob interface rejected binary content (UTF-8 decoding). The accessible historical Markdown and source register references were reviewed; the original workbook formulae, caches, full documents, source claims and visuals have not been independently validated. The new calculation supplement is a standalone diagnostic, not a replacement integrated model. Its calculations and assertions were evaluated in JavaScript; the archived XLSX has not been recalculated. No original artifact or archive manifest was changed. No institutional affiliation or professional certification is implied.

