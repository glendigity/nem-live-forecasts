## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2670` (`v3`: 825 · `v4`: 1516 · `v5`: 329)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,242,169.14` vs AEMO Baseline `A$1,009,584.42` (**+232,584.72**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,222,514.52` vs AEMO Baseline `A$989,803.50` (**+232,711.02**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,437.73` vs AEMO Baseline `A$36,375.09` (**-4,937.36**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,219,505.87` (`69.1 MWh`) vs AEMO Baseline `A$1,001,799.20` (`213.8 MWh`) (**+217,706.67**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.28 | 11.34 | -30.3% |
| QLD1 | 14.33 | 10.46 | -27.0% |
| SA1 | 40.64 | 34.07 | -16.2% |
| TAS1 | 15.40 | 12.01 | -22.0% |
| VIC1 | 15.53 | 12.54 | -19.2% |
