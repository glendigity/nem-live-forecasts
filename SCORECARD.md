## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3612` (`v3`: 825 · `v4`: 1516 · `v5`: 1271)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,520,652.78` vs AEMO Baseline `A$1,270,622.39` (**+250,030.38**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,494,301.53` vs AEMO Baseline `A$1,244,402.53` (**+249,899.00**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,292.66` vs AEMO Baseline `A$45,257.13` (**-5,964.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,537,943.76` (`494.9 MWh`) vs AEMO Baseline `A$1,280,821.54` (`345.5 MWh`) (**+257,122.22**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.29 | 10.28 | -28.1% |
| QLD1 | 12.21 | 9.05 | -25.9% |
| SA1 | 33.52 | 27.58 | -17.7% |
| TAS1 | 16.58 | 12.74 | -23.1% |
| VIC1 | 18.50 | 13.34 | -27.9% |
