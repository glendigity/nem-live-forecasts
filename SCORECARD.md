## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3993` (`v3`: 825 · `v4`: 1516 · `v5`: 1652)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,832,133.69` vs AEMO Baseline `A$1,538,028.38` (**+294,105.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,801,925.56` vs AEMO Baseline `A$1,508,063.11` (**+293,862.46**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,903.11` vs AEMO Baseline `A$50,996.22` (**-6,093.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,857,189.53` (`747.3 MWh`) vs AEMO Baseline `A$1,567,029.35` (`649.5 MWh`) (**+290,160.18**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.71 | 10.07 | -26.5% |
| QLD1 | 11.77 | 8.75 | -25.6% |
| SA1 | 33.67 | 27.78 | -17.5% |
| TAS1 | 18.32 | 13.84 | -24.4% |
| VIC1 | 26.26 | 18.81 | -28.4% |
