## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2992` (`v3`: 825 · `v4`: 1516 · `v5`: 651)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,307,651.29` vs AEMO Baseline `A$1,070,148.55` (**+237,502.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,286,163.90` vs AEMO Baseline `A$1,048,500.16` (**+237,663.74**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,316.33` vs AEMO Baseline `A$38,435.89` (**-5,119.56**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,288,907.20` (`71.6 MWh`) vs AEMO Baseline `A$1,075,386.79` (`338.5 MWh`) (**+213,520.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.44 | 10.92 | -29.3% |
| QLD1 | 13.33 | 9.85 | -26.1% |
| SA1 | 37.07 | 31.27 | -15.7% |
| TAS1 | 14.65 | 11.65 | -20.5% |
| VIC1 | 15.15 | 12.34 | -18.6% |
