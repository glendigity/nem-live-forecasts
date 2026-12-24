## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4375` (`v3`: 825 · `v4`: 1516 · `v5`: 2034)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,889,184.06` vs AEMO Baseline `A$1,582,143.45` (**+307,040.60**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,856,870.99` vs AEMO Baseline `A$1,550,794.43` (**+306,076.55**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,616.66` vs AEMO Baseline `A$52,751.92` (**-6,135.26**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,894,195.73` (`357.8 MWh`) vs AEMO Baseline `A$1,593,591.54` (`355.0 MWh`) (**+300,604.18**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.19 | 9.75 | -26.1% |
| QLD1 | 11.39 | 8.46 | -25.7% |
| SA1 | 31.44 | 26.03 | -17.2% |
| TAS1 | 19.16 | 13.64 | -28.8% |
| VIC1 | 24.70 | 17.78 | -28.0% |
