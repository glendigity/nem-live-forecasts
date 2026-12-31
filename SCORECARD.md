## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6070` (`v3`: 825 · `v4`: 1516 · `v5`: 3729)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,413,861.45` vs AEMO Baseline `A$2,022,087.88` (**+391,773.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,368,538.57` vs AEMO Baseline `A$1,979,782.17` (**+388,756.40**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,138.12` vs AEMO Baseline `A$69,950.62` (**-8,812.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,440,508.18` (`527.9 MWh`) vs AEMO Baseline `A$2,045,001.68` (`304.6 MWh`) (**+395,506.50**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.00 | 9.23 | -23.1% |
| QLD1 | 10.93 | 8.12 | -25.7% |
| SA1 | 26.74 | 21.62 | -19.2% |
| TAS1 | 19.78 | 13.67 | -30.9% |
| VIC1 | 23.02 | 16.54 | -28.2% |
