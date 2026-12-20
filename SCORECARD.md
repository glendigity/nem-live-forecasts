## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3172` (`v3`: 825 · `v4`: 1516 · `v5`: 831)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,356,137.57` vs AEMO Baseline `A$1,101,928.82` (**+254,208.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,333,090.54` vs AEMO Baseline `A$1,078,877.93` (**+254,212.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$35,930.37` vs AEMO Baseline `A$41,379.16` (**-5,448.79**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,367,294.52` (`492.4 MWh`) vs AEMO Baseline `A$1,130,018.75` (`611.5 MWh`) (**+237,275.77**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.06 | 10.77 | -28.5% |
| QLD1 | 12.98 | 9.64 | -25.7% |
| SA1 | 35.61 | 29.94 | -15.9% |
| TAS1 | 15.23 | 11.87 | -22.1% |
| VIC1 | 16.24 | 12.50 | -23.0% |
