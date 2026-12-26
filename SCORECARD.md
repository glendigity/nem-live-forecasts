## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4832` (`v3`: 825 · `v4`: 1516 · `v5`: 2491)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,942,938.20` vs AEMO Baseline `A$1,621,254.04` (**+321,684.15**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,908,089.02` vs AEMO Baseline `A$1,587,722.67` (**+320,366.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,122.50` vs AEMO Baseline `A$55,312.99` (**-6,190.49**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,992,405.28` (`913.0 MWh`) vs AEMO Baseline `A$1,669,885.65` (`812.0 MWh`) (**+322,519.63**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.77 | 9.56 | -25.1% |
| QLD1 | 10.79 | 8.07 | -25.2% |
| SA1 | 29.00 | 24.09 | -16.9% |
| TAS1 | 19.64 | 13.48 | -31.4% |
| VIC1 | 23.48 | 16.85 | -28.2% |
