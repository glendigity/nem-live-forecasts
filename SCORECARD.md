## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4203` (`v3`: 825 · `v4`: 1516 · `v5`: 1862)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,857,893.74` vs AEMO Baseline `A$1,565,732.12` (**+292,161.63**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,826,502.50` vs AEMO Baseline `A$1,535,157.26` (**+291,345.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,922.31` vs AEMO Baseline `A$52,060.79` (**-6,138.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,881,349.45` (`695.1 MWh`) vs AEMO Baseline `A$1,581,656.91` (`356.2 MWh`) (**+299,692.54**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.49 | 9.95 | -26.3% |
| QLD1 | 11.57 | 8.61 | -25.6% |
| SA1 | 32.51 | 26.90 | -17.2% |
| TAS1 | 19.40 | 13.69 | -29.4% |
| VIC1 | 25.20 | 18.08 | -28.2% |
