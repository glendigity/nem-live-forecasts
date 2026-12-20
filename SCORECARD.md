## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3212` (`v3`: 825 · `v4`: 1516 · `v5`: 871)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,359,948.00` vs AEMO Baseline `A$1,103,773.64` (**+256,174.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,336,842.83` vs AEMO Baseline `A$1,080,706.09` (**+256,136.74**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,363.08` vs AEMO Baseline `A$41,967.18` (**-5,604.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,368,169.86` (`446.1 MWh`) vs AEMO Baseline `A$1,130,562.29` (`593.5 MWh`) (**+237,607.57**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.95 | 10.67 | -28.6% |
| QLD1 | 12.85 | 9.55 | -25.6% |
| SA1 | 35.26 | 29.66 | -15.9% |
| TAS1 | 15.08 | 11.77 | -22.0% |
| VIC1 | 16.08 | 12.39 | -23.0% |
