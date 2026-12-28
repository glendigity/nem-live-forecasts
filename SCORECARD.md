## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5311` (`v3`: 825 · `v4`: 1516 · `v5`: 2970)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,104,134.90` vs AEMO Baseline `A$1,740,789.21` (**+363,345.69**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,065,249.04` vs AEMO Baseline `A$1,704,116.23` (**+361,132.81**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,816.82` vs AEMO Baseline `A$58,941.08` (**-7,124.27**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,143,433.11` (`685.2 MWh`) vs AEMO Baseline `A$1,778,688.25` (`621.9 MWh`) (**+364,744.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.37 | 9.38 | -24.2% |
| QLD1 | 10.47 | 7.87 | -24.8% |
| SA1 | 28.17 | 22.77 | -19.2% |
| TAS1 | 18.69 | 13.00 | -30.4% |
| VIC1 | 22.21 | 15.97 | -28.1% |
