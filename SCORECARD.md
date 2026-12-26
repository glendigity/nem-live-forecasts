## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4878` (`v3`: 825 · `v4`: 1516 · `v5`: 2537)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,960,117.85` vs AEMO Baseline `A$1,623,799.97` (**+336,317.88**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,925,068.67` vs AEMO Baseline `A$1,590,243.60` (**+334,825.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,294.25` vs AEMO Baseline `A$55,513.64` (**-6,219.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,997,945.81` (`696.0 MWh`) vs AEMO Baseline `A$1,677,927.10` (`784.8 MWh`) (**+320,018.71**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.69 | 9.52 | -25.0% |
| QLD1 | 10.74 | 8.03 | -25.2% |
| SA1 | 28.83 | 23.93 | -17.0% |
| TAS1 | 19.49 | 13.39 | -31.3% |
| VIC1 | 23.31 | 16.74 | -28.2% |
