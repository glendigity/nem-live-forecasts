## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3669` (`v3`: 825 · `v4`: 1516 · `v5`: 1328)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,601,317.55` vs AEMO Baseline `A$1,324,095.17` (**+277,222.38**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,574,118.51` vs AEMO Baseline `A$1,296,856.02` (**+277,262.49**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$41,316.59` vs AEMO Baseline `A$47,304.33` (**-5,987.75**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,666,182.62` (`752.3 MWh`) vs AEMO Baseline `A$1,401,314.02` (`726.8 MWh`) (**+264,868.60**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.15 | 10.24 | -27.6% |
| QLD1 | 12.09 | 8.98 | -25.7% |
| SA1 | 35.24 | 29.10 | -17.4% |
| TAS1 | 16.93 | 13.10 | -22.6% |
| VIC1 | 21.25 | 15.75 | -25.9% |
