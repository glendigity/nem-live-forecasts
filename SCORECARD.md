## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3698` (`v3`: 825 · `v4`: 1516 · `v5`: 1357)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,740,048.18` vs AEMO Baseline `A$1,461,197.14` (**+278,851.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,712,217.28` vs AEMO Baseline `A$1,433,441.32` (**+278,775.96**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,634.08` vs AEMO Baseline `A$48,616.68` (**-5,982.60**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,772,963.66` (`699.4 MWh`) vs AEMO Baseline `A$1,484,646.13` (`601.1 MWh`) (**+288,317.54**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.09 | 10.22 | -27.5% |
| QLD1 | 12.06 | 8.96 | -25.7% |
| SA1 | 35.39 | 29.12 | -17.7% |
| TAS1 | 17.85 | 13.84 | -22.5% |
| VIC1 | 26.44 | 18.89 | -28.6% |
