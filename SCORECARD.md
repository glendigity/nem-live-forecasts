## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3341` (`v3`: 825 · `v4`: 1516 · `v5`: 1000)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,385,289.67` vs AEMO Baseline `A$1,132,469.14` (**+252,820.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,361,381.58` vs AEMO Baseline `A$1,108,744.70` (**+252,636.88**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,229.77` vs AEMO Baseline `A$43,034.49` (**-5,804.71**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,396,681.41` (`394.6 MWh`) vs AEMO Baseline `A$1,148,065.29` (`265.6 MWh`) (**+248,616.13**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.81 | 10.64 | -28.2% |
| QLD1 | 12.69 | 9.39 | -26.0% |
| SA1 | 34.25 | 28.80 | -15.9% |
| TAS1 | 14.81 | 11.55 | -22.0% |
| VIC1 | 15.71 | 12.08 | -23.1% |
