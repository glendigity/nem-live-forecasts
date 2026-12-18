## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2536` (`v3`: 825 · `v4`: 1516 · `v5`: 195)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,179,814.78` vs AEMO Baseline `A$973,987.97` (**+205,826.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,161,375.35` vs AEMO Baseline `A$955,061.48` (**+206,313.87**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,755.65` vs AEMO Baseline `A$35,590.83` (**-4,835.19**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,185,899.07` (`337.1 MWh`) vs AEMO Baseline `A$975,750.83` (`471.2 MWh`) (**+210,148.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.30 | 11.29 | -30.8% |
| QLD1 | 14.32 | 10.49 | -26.7% |
| SA1 | 42.21 | 35.55 | -15.8% |
| TAS1 | 15.58 | 12.07 | -22.5% |
| VIC1 | 15.65 | 12.64 | -19.3% |
