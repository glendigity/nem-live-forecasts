## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4226` (`v3`: 825 · `v4`: 1516 · `v5`: 1885)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,868,639.93` vs AEMO Baseline `A$1,574,439.12` (**+294,200.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,837,045.00` vs AEMO Baseline `A$1,543,655.79` (**+293,389.21**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,098.78` vs AEMO Baseline `A$52,246.25` (**-6,147.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,890,038.43` (`699.0 MWh`) vs AEMO Baseline `A$1,585,542.78` (`435.5 MWh`) (**+304,495.65**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.49 | 9.96 | -26.2% |
| QLD1 | 11.58 | 8.62 | -25.6% |
| SA1 | 32.35 | 26.78 | -17.2% |
| TAS1 | 19.42 | 13.76 | -29.2% |
| VIC1 | 25.19 | 18.10 | -28.2% |
