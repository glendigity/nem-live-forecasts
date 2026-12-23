## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4011` (`v3`: 825 · `v4`: 1516 · `v5`: 1670)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,832,505.61` vs AEMO Baseline `A$1,537,957.46` (**+294,548.14**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,802,264.15` vs AEMO Baseline `A$1,507,983.86` (**+294,280.29**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,941.48` vs AEMO Baseline `A$51,039.27` (**-6,097.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,857,154.36` (`744.6 MWh`) vs AEMO Baseline `A$1,566,557.72` (`657.2 MWh`) (**+290,596.64**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.67 | 10.05 | -26.5% |
| QLD1 | 11.73 | 8.73 | -25.6% |
| SA1 | 33.54 | 27.68 | -17.5% |
| TAS1 | 18.46 | 13.85 | -25.0% |
| VIC1 | 26.14 | 18.73 | -28.4% |
