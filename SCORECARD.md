## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3831` (`v3`: 825 · `v4`: 1516 · `v5`: 1490)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,832,752.38` vs AEMO Baseline `A$1,542,599.56` (**+290,152.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,803,825.61` vs AEMO Baseline `A$1,513,763.94` (**+290,061.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,107.33` vs AEMO Baseline `A$50,197.38` (**-6,090.06**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,831,087.93` (`79.3 MWh`) vs AEMO Baseline `A$1,547,080.90` (`65.3 MWh`) (**+284,007.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.81 | 10.02 | -27.4% |
| QLD1 | 11.85 | 8.80 | -25.8% |
| SA1 | 34.84 | 28.71 | -17.6% |
| TAS1 | 17.72 | 13.90 | -21.6% |
| VIC1 | 27.08 | 19.29 | -28.8% |
