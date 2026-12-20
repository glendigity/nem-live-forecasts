## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3312` (`v3`: 825 · `v4`: 1516 · `v5`: 971)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,385,965.72` vs AEMO Baseline `A$1,132,177.31` (**+253,788.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,362,298.04` vs AEMO Baseline `A$1,108,668.28` (**+253,629.76**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,061.76` vs AEMO Baseline `A$42,870.81` (**-5,809.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,391,632.34` (`187.1 MWh`) vs AEMO Baseline `A$1,143,523.34` (`164.8 MWh`) (**+248,109.00**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.74 | 10.54 | -28.5% |
| QLD1 | 12.66 | 9.42 | -25.6% |
| SA1 | 34.47 | 28.98 | -15.9% |
| TAS1 | 14.87 | 11.60 | -22.0% |
| VIC1 | 15.78 | 12.14 | -23.0% |
