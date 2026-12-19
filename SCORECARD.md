## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2972` (`v3`: 825 · `v4`: 1516 · `v5`: 631)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,298,394.17` vs AEMO Baseline `A$1,055,162.12` (**+243,232.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,277,062.61` vs AEMO Baseline `A$1,033,730.39` (**+243,332.22**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,165.91` vs AEMO Baseline `A$38,292.67` (**-5,126.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,288,092.08` (`224.0 MWh`) vs AEMO Baseline `A$1,077,941.54` (`573.5 MWh`) (**+210,150.54**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.51 | 10.97 | -29.2% |
| QLD1 | 13.40 | 9.90 | -26.1% |
| SA1 | 37.28 | 31.44 | -15.7% |
| TAS1 | 14.71 | 11.69 | -20.5% |
| VIC1 | 15.21 | 12.39 | -18.6% |
