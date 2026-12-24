## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4232` (`v3`: 825 · `v4`: 1516 · `v5`: 1891)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,869,896.48` vs AEMO Baseline `A$1,574,556.70` (**+295,339.78**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,838,268.21` vs AEMO Baseline `A$1,543,756.70` (**+294,511.51**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,127.66` vs AEMO Baseline `A$52,277.62` (**-6,149.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,889,926.18` (`696.3 MWh`) vs AEMO Baseline `A$1,585,720.94` (`450.9 MWh`) (**+304,205.25**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.48 | 9.95 | -26.1% |
| QLD1 | 11.58 | 8.61 | -25.7% |
| SA1 | 32.31 | 26.75 | -17.2% |
| TAS1 | 19.45 | 13.79 | -29.1% |
| VIC1 | 25.21 | 18.10 | -28.2% |
