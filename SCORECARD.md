## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3640` (`v3`: 825 · `v4`: 1516 · `v5`: 1299)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,536,810.13` vs AEMO Baseline `A$1,293,076.79` (**+243,733.35**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,510,208.05` vs AEMO Baseline `A$1,266,495.26` (**+243,712.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,621.63` vs AEMO Baseline `A$45,568.55` (**-5,946.92**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,542,295.39` (`423.5 MWh`) vs AEMO Baseline `A$1,291,673.67` (`237.5 MWh`) (**+250,621.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.21 | 10.25 | -27.9% |
| QLD1 | 12.16 | 9.00 | -25.9% |
| SA1 | 33.66 | 27.66 | -17.8% |
| TAS1 | 16.73 | 12.88 | -23.0% |
| VIC1 | 19.01 | 13.72 | -27.8% |
