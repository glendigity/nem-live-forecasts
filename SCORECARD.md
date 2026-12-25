## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4682` (`v3`: 825 · `v4`: 1516 · `v5`: 2341)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,931,169.59` vs AEMO Baseline `A$1,610,028.57` (**+321,141.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,897,366.44` vs AEMO Baseline `A$1,577,394.75` (**+319,971.69**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,275.75` vs AEMO Baseline `A$54,403.43` (**-6,127.68**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,945,493.28` (`428.5 MWh`) vs AEMO Baseline `A$1,631,812.95` (`452.7 MWh`) (**+313,680.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.93 | 9.66 | -25.3% |
| QLD1 | 10.96 | 8.17 | -25.5% |
| SA1 | 29.71 | 24.66 | -17.0% |
| TAS1 | 19.30 | 13.56 | -29.7% |
| VIC1 | 23.98 | 17.19 | -28.3% |
