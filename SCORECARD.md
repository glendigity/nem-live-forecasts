## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5623` (`v3`: 825 · `v4`: 1516 · `v5`: 3282)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,332,171.13` vs AEMO Baseline `A$1,915,073.09` (**+417,098.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,289,925.96` vs AEMO Baseline `A$1,875,492.27` (**+414,433.69**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$55,729.31` vs AEMO Baseline `A$63,683.95` (**-7,954.64**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,308,100.83` (`286.6 MWh`) vs AEMO Baseline `A$1,936,959.47` (`489.7 MWh`) (**+371,141.35**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.24 | 9.32 | -23.8% |
| QLD1 | 10.74 | 8.05 | -25.0% |
| SA1 | 27.73 | 22.38 | -19.3% |
| TAS1 | 19.62 | 13.59 | -30.8% |
| VIC1 | 24.16 | 17.41 | -28.0% |
