## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4929` (`v3`: 825 · `v4`: 1516 · `v5`: 2588)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,019,047.88` vs AEMO Baseline `A$1,673,817.91` (**+345,229.97**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,983,301.17` vs AEMO Baseline `A$1,639,661.54` (**+343,639.63**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,403.45` vs AEMO Baseline `A$55,773.84` (**-6,370.39**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,027,628.34` (`23.0 MWh`) vs AEMO Baseline `A$1,691,275.49` (`150.8 MWh`) (**+336,352.85**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.66 | 9.50 | -25.0% |
| QLD1 | 10.72 | 8.01 | -25.3% |
| SA1 | 28.65 | 23.76 | -17.1% |
| TAS1 | 19.35 | 13.31 | -31.2% |
| VIC1 | 23.15 | 16.64 | -28.1% |
