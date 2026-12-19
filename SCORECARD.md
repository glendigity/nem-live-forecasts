## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2831` (`v3`: 825 · `v4`: 1516 · `v5`: 490)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,261,119.19` vs AEMO Baseline `A$1,036,481.68` (**+224,637.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,240,766.80` vs AEMO Baseline `A$1,015,812.96` (**+224,953.84**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,545.84` vs AEMO Baseline `A$37,454.08` (**-4,908.24**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,271,416.15` (`483.4 MWh`) vs AEMO Baseline `A$1,052,717.29` (`505.5 MWh`) (**+218,698.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.94 | 11.24 | -29.5% |
| QLD1 | 13.85 | 10.18 | -26.5% |
| SA1 | 38.83 | 32.76 | -15.6% |
| TAS1 | 14.98 | 11.91 | -20.5% |
| VIC1 | 15.33 | 12.56 | -18.1% |
