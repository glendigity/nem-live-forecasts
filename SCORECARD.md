## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5759` (`v3`: 825 · `v4`: 1516 · `v5`: 3418)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,336,758.31` vs AEMO Baseline `A$1,945,934.76` (**+390,823.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,293,879.44` vs AEMO Baseline `A$1,905,727.97` (**+388,151.47**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,535.70` vs AEMO Baseline `A$65,146.46` (**-8,610.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,338,936.27` (`253.3 MWh`) vs AEMO Baseline `A$1,956,340.32` (`219.0 MWh`) (**+382,595.95**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.09 | 9.23 | -23.6% |
| QLD1 | 10.75 | 8.06 | -25.0% |
| SA1 | 27.60 | 22.31 | -19.2% |
| TAS1 | 20.05 | 13.78 | -31.3% |
| VIC1 | 23.75 | 17.06 | -28.1% |
