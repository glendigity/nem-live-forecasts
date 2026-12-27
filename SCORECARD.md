## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4963` (`v3`: 825 · `v4`: 1516 · `v5`: 2622)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,020,180.28` vs AEMO Baseline `A$1,676,334.16` (**+343,846.12**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,984,200.24` vs AEMO Baseline `A$1,642,056.31` (**+342,143.92**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,531.32` vs AEMO Baseline `A$55,962.21` (**-6,430.89**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,033,715.60` (`204.7 MWh`) vs AEMO Baseline `A$1,697,979.55` (`169.5 MWh`) (**+335,736.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.60 | 9.46 | -24.9% |
| QLD1 | 10.67 | 7.97 | -25.3% |
| SA1 | 28.49 | 23.63 | -17.1% |
| TAS1 | 19.29 | 13.27 | -31.2% |
| VIC1 | 23.05 | 16.57 | -28.1% |
