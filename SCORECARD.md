## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2889` (`v3`: 825 · `v4`: 1516 · `v5`: 548)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,271,097.27` vs AEMO Baseline `A$1,037,267.35` (**+233,829.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,250,253.21` vs AEMO Baseline `A$1,016,127.29` (**+234,125.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,920.04` vs AEMO Baseline `A$37,879.37` (**-4,959.32**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,292,490.83` (`702.6 MWh`) vs AEMO Baseline `A$1,074,800.38` (`856.5 MWh`) (**+217,690.45**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.79 | 11.18 | -29.2% |
| QLD1 | 13.70 | 10.11 | -26.2% |
| SA1 | 38.16 | 32.19 | -15.7% |
| TAS1 | 14.88 | 11.87 | -20.2% |
| VIC1 | 15.17 | 12.49 | -17.7% |
