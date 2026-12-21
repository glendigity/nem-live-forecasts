## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3529` (`v3`: 825 · `v4`: 1516 · `v5`: 1188)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,500,102.47` vs AEMO Baseline `A$1,240,275.12` (**+259,827.35**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,474,589.14` vs AEMO Baseline `A$1,214,921.50` (**+259,667.64**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,767.34` vs AEMO Baseline `A$44,764.21` (**-5,996.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,516,330.24` (`350.3 MWh`) vs AEMO Baseline `A$1,268,666.77` (`382.1 MWh`) (**+247,663.47**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.45 | 10.39 | -28.0% |
| QLD1 | 12.40 | 9.17 | -26.0% |
| SA1 | 34.08 | 28.07 | -17.6% |
| TAS1 | 16.29 | 12.50 | -23.2% |
| VIC1 | 17.76 | 13.10 | -26.2% |
