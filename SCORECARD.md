## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3178` (`v3`: 825 · `v4`: 1516 · `v5`: 837)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,356,137.57` vs AEMO Baseline `A$1,101,928.82` (**+254,208.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,333,090.54` vs AEMO Baseline `A$1,078,877.93` (**+254,212.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,150.23` vs AEMO Baseline `A$41,599.02` (**-5,448.79**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,369,276.52` (`492.4 MWh`) vs AEMO Baseline `A$1,129,981.81` (`611.5 MWh`) (**+239,294.70**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.04 | 10.75 | -28.5% |
| QLD1 | 12.96 | 9.63 | -25.7% |
| SA1 | 35.55 | 29.89 | -15.9% |
| TAS1 | 15.21 | 11.85 | -22.1% |
| VIC1 | 16.22 | 12.48 | -23.0% |
