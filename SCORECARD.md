## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6118` (`v3`: 825 · `v4`: 1516 · `v5`: 3777)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,441,473.86` vs AEMO Baseline `A$2,038,690.40` (**+402,783.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,395,701.44` vs AEMO Baseline `A$1,995,709.16` (**+399,992.28**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,531.49` vs AEMO Baseline `A$70,380.57` (**-8,849.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,474,831.49` (`858.8 MWh`) vs AEMO Baseline `A$2,077,283.56` (`860.5 MWh`) (**+397,547.92**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.96 | 9.24 | -22.8% |
| QLD1 | 10.98 | 8.18 | -25.5% |
| SA1 | 26.76 | 21.78 | -18.6% |
| TAS1 | 19.70 | 13.66 | -30.6% |
| VIC1 | 22.90 | 16.45 | -28.2% |
