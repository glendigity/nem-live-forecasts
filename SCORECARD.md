## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4935` (`v3`: 825 · `v4`: 1516 · `v5`: 2594)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,018,787.88` vs AEMO Baseline `A$1,673,587.35` (**+345,200.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,983,024.50` vs AEMO Baseline `A$1,639,414.31` (**+343,610.19**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,418.31` vs AEMO Baseline `A$55,803.01` (**-6,384.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,027,647.90` (`38.4 MWh`) vs AEMO Baseline `A$1,691,297.49` (`166.1 MWh`) (**+336,350.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.65 | 9.49 | -25.0% |
| QLD1 | 10.72 | 8.01 | -25.3% |
| SA1 | 28.61 | 23.74 | -17.0% |
| TAS1 | 19.33 | 13.30 | -31.2% |
| VIC1 | 23.13 | 16.62 | -28.1% |
