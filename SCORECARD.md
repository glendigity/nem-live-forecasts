## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2584` (`v3`: 825 · `v4`: 1516 · `v5`: 243)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,206,470.85` vs AEMO Baseline `A$971,083.25` (**+235,387.61**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,187,463.12` vs AEMO Baseline `A$951,782.74` (**+235,680.38**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,177.47` vs AEMO Baseline `A$36,061.76` (**-4,884.29**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,206,083.91` (`553.4 MWh`) vs AEMO Baseline `A$984,207.28` (`684.7 MWh`) (**+221,876.63**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.44 | 11.50 | -30.0% |
| QLD1 | 14.63 | 10.65 | -27.2% |
| SA1 | 41.44 | 34.93 | -15.7% |
| TAS1 | 15.51 | 12.12 | -21.9% |
| VIC1 | 15.51 | 12.59 | -18.8% |
