## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5753` (`v3`: 825 · `v4`: 1516 · `v5`: 3412)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,336,715.06` vs AEMO Baseline `A$1,945,934.76` (**+390,780.30**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,293,844.53` vs AEMO Baseline `A$1,905,727.97` (**+388,116.55**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,511.84` vs AEMO Baseline `A$65,118.41` (**-8,606.57**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,321,593.94` (`245.6 MWh`) vs AEMO Baseline `A$1,939,005.28` (`219.0 MWh`) (**+382,588.65**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.10 | 9.23 | -23.7% |
| QLD1 | 10.76 | 8.07 | -25.0% |
| SA1 | 27.52 | 22.25 | -19.2% |
| TAS1 | 20.01 | 13.79 | -31.1% |
| VIC1 | 23.77 | 17.08 | -28.1% |
