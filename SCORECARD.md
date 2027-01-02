## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-03 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6724` (`v3`: 825 · `v4`: 1516 · `v5`: 4383)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,646,421.72` vs AEMO Baseline `A$2,149,663.63` (**+496,758.10**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,596,514.06` vs AEMO Baseline `A$2,103,641.62` (**+492,872.44**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,934.43` vs AEMO Baseline `A$75,164.21` (**-9,229.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,682,265.62` (`711.9 MWh`) vs AEMO Baseline `A$2,207,446.83` (`833.0 MWh`) (**+474,818.79**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.46 | 8.89 | -22.5% |
| QLD1 | 10.49 | 7.82 | -25.4% |
| SA1 | 26.01 | 21.28 | -18.2% |
| TAS1 | 18.86 | 13.19 | -30.1% |
| VIC1 | 21.74 | 15.49 | -28.8% |
