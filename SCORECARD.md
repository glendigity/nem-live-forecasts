## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5678` (`v3`: 825 · `v4`: 1516 · `v5`: 3337)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,337,364.70` vs AEMO Baseline `A$1,945,182.87` (**+392,181.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,294,725.03` vs AEMO Baseline `A$1,905,141.53` (**+389,583.50**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,151.15` vs AEMO Baseline `A$64,124.62` (**-7,973.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,324,370.17` (`292.4 MWh`) vs AEMO Baseline `A$1,943,229.99` (`295.2 MWh`) (**+381,140.18**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.19 | 9.29 | -23.8% |
| QLD1 | 10.82 | 8.11 | -25.0% |
| SA1 | 27.57 | 22.27 | -19.2% |
| TAS1 | 19.72 | 13.64 | -30.8% |
| VIC1 | 24.05 | 17.27 | -28.2% |
