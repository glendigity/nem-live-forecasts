## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4671` (`v3`: 825 · `v4`: 1516 · `v5`: 2330)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,931,076.70` vs AEMO Baseline `A$1,610,028.57` (**+321,048.12**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,897,315.21` vs AEMO Baseline `A$1,577,394.75` (**+319,920.46**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,251.00` vs AEMO Baseline `A$54,378.47` (**-6,127.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,944,187.62` (`406.8 MWh`) vs AEMO Baseline `A$1,631,531.92` (`452.7 MWh`) (**+312,655.69**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.95 | 9.66 | -25.4% |
| QLD1 | 10.99 | 8.19 | -25.5% |
| SA1 | 29.77 | 24.71 | -17.0% |
| TAS1 | 19.28 | 13.55 | -29.7% |
| VIC1 | 24.03 | 17.22 | -28.3% |
