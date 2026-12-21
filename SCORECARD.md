## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3540` (`v3`: 825 · `v4`: 1516 · `v5`: 1199)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,503,296.16` vs AEMO Baseline `A$1,250,215.51` (**+253,080.65**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,477,741.16` vs AEMO Baseline `A$1,224,753.56` (**+252,987.60**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,790.98` vs AEMO Baseline `A$44,789.66` (**-5,998.68**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,514,110.96` (`321.8 MWh`) vs AEMO Baseline `A$1,264,512.62` (`264.6 MWh`) (**+249,598.35**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.43 | 10.37 | -28.2% |
| QLD1 | 12.37 | 9.14 | -26.0% |
| SA1 | 33.99 | 28.00 | -17.6% |
| TAS1 | 16.26 | 12.48 | -23.2% |
| VIC1 | 17.73 | 13.08 | -26.2% |
