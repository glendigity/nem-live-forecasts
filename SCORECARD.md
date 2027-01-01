## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6438` (`v3`: 825 · `v4`: 1516 · `v5`: 4097)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,557,136.76` vs AEMO Baseline `A$2,098,681.58` (**+458,455.18**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,509,091.94` vs AEMO Baseline `A$2,054,078.25` (**+455,013.69**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,856.03` vs AEMO Baseline `A$72,664.30` (**-8,808.27**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,596,851.54` (`813.8 MWh`) vs AEMO Baseline `A$2,152,168.88` (`834.3 MWh`) (**+444,682.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.69 | 9.04 | -22.6% |
| QLD1 | 10.71 | 7.99 | -25.4% |
| SA1 | 26.42 | 21.37 | -19.1% |
| TAS1 | 19.20 | 13.42 | -30.1% |
| VIC1 | 22.35 | 15.94 | -28.7% |
