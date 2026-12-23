## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3917` (`v3`: 825 · `v4`: 1516 · `v5`: 1576)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,823,355.72` vs AEMO Baseline `A$1,538,703.25` (**+284,652.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,793,655.21` vs AEMO Baseline `A$1,509,331.38` (**+284,323.83**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,560.01` vs AEMO Baseline `A$50,637.34` (**-6,077.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,848,690.50` (`563.6 MWh`) vs AEMO Baseline `A$1,556,708.23` (`336.5 MWh`) (**+291,982.27**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.70 | 10.01 | -26.9% |
| QLD1 | 11.75 | 8.75 | -25.6% |
| SA1 | 34.16 | 28.17 | -17.5% |
| TAS1 | 17.88 | 13.85 | -22.5% |
| VIC1 | 26.63 | 19.00 | -28.7% |
