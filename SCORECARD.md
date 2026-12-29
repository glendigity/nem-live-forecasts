## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5574` (`v3`: 825 · `v4`: 1516 · `v5`: 3233)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,230,044.75` vs AEMO Baseline `A$1,853,063.74` (**+376,981.01**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,188,888.60` vs AEMO Baseline `A$1,814,324.85` (**+374,563.75**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$54,235.90` vs AEMO Baseline `A$61,808.92` (**-7,573.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,249,737.20` (`530.8 MWh`) vs AEMO Baseline `A$1,876,179.27` (`599.8 MWh`) (**+373,557.93**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.16 | 9.26 | -23.9% |
| QLD1 | 10.50 | 7.92 | -24.5% |
| SA1 | 27.79 | 22.45 | -19.2% |
| TAS1 | 19.33 | 13.35 | -30.9% |
| VIC1 | 23.11 | 16.56 | -28.3% |
