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

## Fresh historical workbook calculation — 26 November 2026

The historical `versions/original/VRT_Financial_Model.xlsx` was recovered as a byte-identical copy from the owner's Library. SHA-256 `baefb972845867db129ed5674bcbb43fe683c00dbaf61a832854b9a4821f2cbf` and Git blob SHA-1 `98b092266f7300181513314cae56ab8802242f56` match the audited GitHub artifact. This exact copy was imported into an isolated spreadsheet engine (artifact_tool), and `workbook.recalculate()` was called. All 1,320 stored formula results were comparable and reproduced: numeric tolerance absolute 1e-8 + relative 1e-9, exact match for comparable text/Boolean results. No cached formula error or mismatch was detected in the comparison. All 23 numeric mechanical checks in Checks!B4:B26 were within 1e-8 of zero (maximum absolute residual 1.46e-11).

In a disposable in-memory copy, a reduction of Assumptions!B16 terminal growth by one percentage point decreased the twelve-month DCF value per share and the blended target, as expected. Restoring the original input reproduced the original DCF and blended target. No alternative scenario value was substituted into the historical report or model.

The original file was never exported or saved. The original SHA-256 was rechecked and remained unchanged. This is a fresh computational verification of the historical edition, not the later presentation workbook, full Excel compatibility, independent valuation judgement or primary-source accuracy. The later edition's calculation and the full source/report reconciliation remain outstanding.

## Workbook edition parity — 26 November 2026

Both workbook editions were decoded directly from GitHub. All 1,843 original numeric/Boolean-or-formula cells match the corresponding presentation cells, including all 1,320 original formula cells, by sheet name, address, formula text and cached value. No original such cell was removed or changed. The five added formula cells are Readme!B13:B17, linked respectively to DCF!B20, B27, B28, B30 and B33. This establishes core computational-cell parity with the freshly recalculated historical edition, not identical text, styles, comments, metadata, defined names or a separate execution of the presentation workbook.

Both archived files remain byte-for-byte unchanged.

## Selected historical source reconciliation — 26 November 2026

The [Vertiv Form 10-Q for 30 June 2026](https://www.sec.gov/Archives/edgar/data/1674101/000162828026050609/vrt-20260630.htm) supports the historical workbook's Assumptions!B7:B9 cash and equivalents ($2,810.6m), short-term investments ($300m) and long-term debt net ($2,939.8m). Net carrying debt must be distinguished from gross principal, current maturities and other definitions of enterprise-value debt. This is a selected source check, not confirmation of all historical inputs, forecast assumptions or fair value. No subsequent information or numerical changes were introduced.
