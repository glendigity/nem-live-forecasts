## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2631` (`v3`: 825 · `v4`: 1516 · `v5`: 290)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,219,869.66` vs AEMO Baseline `A$976,191.34` (**+243,678.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,200,579.84` vs AEMO Baseline `A$956,807.50` (**+243,772.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,342.18` vs AEMO Baseline `A$36,263.67` (**-4,921.49**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,216,155.18` (`381.2 MWh`) vs AEMO Baseline `A$997,407.89` (`627.8 MWh`) (**+218,747.28**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.36 | 11.42 | -30.2% |
| QLD1 | 14.47 | 10.55 | -27.1% |
| SA1 | 40.87 | 34.42 | -15.8% |
| TAS1 | 15.43 | 12.04 | -22.0% |
| VIC1 | 15.44 | 12.51 | -19.0% |
