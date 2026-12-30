## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6017` (`v3`: 825 · `v4`: 1516 · `v5`: 3676)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,410,298.24` vs AEMO Baseline `A$2,002,628.17` (**+407,670.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,365,652.20` vs AEMO Baseline `A$1,960,916.66` (**+404,735.55**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,778.92` vs AEMO Baseline `A$69,597.26` (**-8,818.34**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,404,499.11` (`190.3 MWh`) vs AEMO Baseline `A$2,008,174.50` (`196.6 MWh`) (**+396,324.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.05 | 9.24 | -23.3% |
| QLD1 | 10.97 | 8.14 | -25.7% |
| SA1 | 26.72 | 21.59 | -19.2% |
| TAS1 | 19.75 | 13.56 | -31.3% |
| VIC1 | 23.09 | 16.58 | -28.2% |
