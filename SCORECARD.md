## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5832` (`v3`: 825 · `v4`: 1516 · `v5`: 3491)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,319,084.62` vs AEMO Baseline `A$1,941,143.99` (**+377,940.63**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,275,878.22` vs AEMO Baseline `A$1,900,770.53` (**+375,107.69**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,107.56` vs AEMO Baseline `A$66,694.49` (**-8,586.93**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,340,270.99` (`489.2 MWh`) vs AEMO Baseline `A$1,958,480.39` (`355.9 MWh`) (**+381,790.59**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.02 | 9.25 | -23.0% |
| QLD1 | 10.73 | 8.04 | -25.1% |
| SA1 | 27.28 | 22.06 | -19.1% |
| TAS1 | 20.03 | 13.67 | -31.8% |
| VIC1 | 23.54 | 16.90 | -28.2% |
