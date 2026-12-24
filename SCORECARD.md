## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4311` (`v3`: 825 · `v4`: 1516 · `v5`: 1970)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,880,688.15` vs AEMO Baseline `A$1,577,651.38` (**+303,036.77**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,848,700.08` vs AEMO Baseline `A$1,546,594.03` (**+302,106.05**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,396.25` vs AEMO Baseline `A$52,545.72` (**-6,149.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,894,716.59` (`676.8 MWh`) vs AEMO Baseline `A$1,593,461.02` (`638.0 MWh`) (**+301,255.57**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.30 | 9.82 | -26.1% |
| QLD1 | 11.48 | 8.52 | -25.8% |
| SA1 | 31.81 | 26.34 | -17.2% |
| TAS1 | 19.27 | 13.70 | -28.9% |
| VIC1 | 24.92 | 17.92 | -28.1% |
