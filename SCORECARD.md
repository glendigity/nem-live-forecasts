## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6145` (`v3`: 825 · `v4`: 1516 · `v5`: 3804)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,455,780.61` vs AEMO Baseline `A$2,041,211.85` (**+414,568.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,409,728.51` vs AEMO Baseline `A$1,998,080.35` (**+411,648.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,687.15` vs AEMO Baseline `A$70,545.21` (**-8,858.06**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,484,831.69` (`899.2 MWh`) vs AEMO Baseline `A$2,085,806.87` (`898.7 MWh`) (**+399,024.81**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.98 | 9.26 | -22.7% |
| QLD1 | 10.97 | 8.18 | -25.4% |
| SA1 | 26.78 | 21.78 | -18.7% |
| TAS1 | 19.66 | 13.66 | -30.5% |
| VIC1 | 22.85 | 16.42 | -28.1% |
