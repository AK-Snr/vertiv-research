# Historical research review — scope and acceptance

**Audited starting commit:** `7a62f811d0ed1aa0a5de48e231089f83e346dadd`. **Information date:** 10 October 2026 (historical source edition).

## Owner's numerical freeze

Preserve every original financial figure, assumption, valuation, scenario, forecast, price target and research conclusion. Do not refresh the historical information date or introduce later market data. Do not alter Excel inputs or formula outputs. Any verified discrepancy must be documented, not silently repaired. Numerical changes require separate owner approval. Explanations, methodology, sources, structure and professional presentation may be improved without changing the numerical record or misrepresenting its reliability.

## Project-specific review focus

Explain the historical DCF versus earnings-multiple valuation divergence, terminal economics, capital expenditure and customer-deposit sensitivity, the acquisition assumptions and the distinction between guidance, estimates and actual results.

## Coverage

The repository inventory, original root README, archive manifest and accessible historical narrative were inspected in the initial review. Full original workbook formula-level verification, complete binary report and presentation inspection, and cross-document reconciliation have not been completed. The initial connector requests for binary content failed. No independent professional certification is represented. No final quality score has been assigned. Historical financial figures are preserved, not declared independently correct.

The previously proposed November refresh is withdrawn from the active branch tree under the owner's instruction. All original research artifacts and the original archive manifest remain unchanged. Git history preserves the prior draft for traceability.

## Read-only workbook structural inspection — 26 November 2026

Original workbook bytes were retrieved via the authenticated GitHub contents interface at the audited starting commit. The ZIP central directory was parsed, stored/DEFLATE members decoded and each member CRC-32 and uncompressed length checked. Workbook relationship targets were resolved and worksheet XML inspected for formula elements, stored result values, cached error cells and literal broken-reference tokens. Namespaced worksheet tags were included. No workbook was modified or exported.

| File | Git blob SHA | Worksheets | Formula cells |
|---|---|---:|---:|
| `reports/Vertiv_Financial_Model.xlsx` | `ddc909b1f0c6df659a0763b4906ab59e2b1d2a27` | 14 | 1325 |
| `versions/original/VRT_Financial_Model.xlsx` | `98b092266f7300181513314cae56ab8802242f56` | 14 | 1320 |

For both inspected workbooks: all ZIP member checks passed; every detected formula cell contained a nonempty stored result; no cached error-typed cells, literal `#REF!` formula tokens, external workbook-link XML parts or embedded VBA project were detected. Workbook calculation metadata requests full calculation on load. These are structural checks, not a calculation-engine run, Excel compatibility certification, source reconciliation, circularity proof or independent validation of inputs, forecasts or valuation. Counts refer to formula-bearing cells, not unique formulas. Cached values can be stale or incorrect.

The five additional formula cells in the presentation edition occur on the Readme worksheet. Matching aggregate counts elsewhere do not establish identical formulas or numerical outputs.

Remaining: fresh recalculation in a supported spreadsheet engine; cell-level formula and scenario checks; historical primary-source validation; cross-deliverable reconciliation; complete publication and confidentiality review. Any numerical discrepancy must be recorded separately without modifying the original figures.

## Archive integrity — 26 November 2026

All 8 entries in the original `ARCHIVE_MANIFEST.json` were fetched as base64 from the audited starting commit, decoded to bytes, and compared against the manifest's SHA-256 digest and size. The SHA-256 implementation passed the standard ASCII "abc" known-answer test before use. 8/8 entries matched both digest and size. This verifies byte preservation relative to the recorded manifest, not authorship, factual accuracy, or visual quality. No archived file or manifest was edited.
