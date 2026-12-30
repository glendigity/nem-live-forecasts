## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5912` (`v3`: 825 · `v4`: 1516 · `v5`: 3571)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,355,672.86` vs AEMO Baseline `A$1,953,906.55` (**+401,766.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,311,578.91` vs AEMO Baseline `A$1,912,689.21` (**+398,889.70**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,961.09` vs AEMO Baseline `A$67,604.51` (**-8,643.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,394,813.32` (`722.3 MWh`) vs AEMO Baseline `A$2,001,558.36` (`699.2 MWh`) (**+393,254.96**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.13 | 9.33 | -23.1% |
| QLD1 | 10.98 | 8.16 | -25.6% |
| SA1 | 27.02 | 21.85 | -19.1% |
| TAS1 | 19.95 | 13.69 | -31.4% |
| VIC1 | 23.34 | 16.77 | -28.2% |
