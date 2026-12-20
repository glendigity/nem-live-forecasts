## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3236` (`v3`: 825 · `v4`: 1516 · `v5`: 895)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,361,987.21` vs AEMO Baseline `A$1,104,492.05` (**+257,495.16**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,338,841.62` vs AEMO Baseline `A$1,081,416.17` (**+257,425.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,432.44` vs AEMO Baseline `A$42,205.25` (**-5,772.81**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,367,648.98` (`419.0 MWh`) vs AEMO Baseline `A$1,130,666.94` (`584.4 MWh`) (**+236,982.05**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.90 | 10.63 | -28.6% |
| QLD1 | 12.79 | 9.52 | -25.6% |
| SA1 | 35.05 | 29.49 | -15.9% |
| TAS1 | 15.00 | 11.71 | -22.0% |
| VIC1 | 16.01 | 12.33 | -23.0% |
