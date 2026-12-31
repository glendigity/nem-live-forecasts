## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6151` (`v3`: 825 · `v4`: 1516 · `v5`: 3810)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,455,426.18` vs AEMO Baseline `A$2,039,951.91` (**+415,474.27**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,409,364.27` vs AEMO Baseline `A$1,996,791.72` (**+412,572.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,693.86` vs AEMO Baseline `A$70,551.73` (**-8,857.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,491,987.00` (`908.3 MWh`) vs AEMO Baseline `A$2,091,696.88` (`925.2 MWh`) (**+400,290.12**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.97 | 9.26 | -22.7% |
| QLD1 | 10.97 | 8.18 | -25.4% |
| SA1 | 26.76 | 21.77 | -18.7% |
| TAS1 | 19.64 | 13.66 | -30.5% |
| VIC1 | 22.83 | 16.41 | -28.1% |
