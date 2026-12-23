## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4005` (`v3`: 825 · `v4`: 1516 · `v5`: 1664)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,832,588.85` vs AEMO Baseline `A$1,537,957.46` (**+294,631.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,802,355.73` vs AEMO Baseline `A$1,507,983.86` (**+294,371.87**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,928.77` vs AEMO Baseline `A$51,023.72` (**-6,094.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,856,972.56` (`753.7 MWh`) vs AEMO Baseline `A$1,566,212.98` (`657.2 MWh`) (**+290,759.58**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.68 | 10.05 | -26.5% |
| QLD1 | 11.74 | 8.74 | -25.6% |
| SA1 | 33.58 | 27.71 | -17.5% |
| TAS1 | 18.39 | 13.86 | -24.6% |
| VIC1 | 26.18 | 18.75 | -28.4% |
