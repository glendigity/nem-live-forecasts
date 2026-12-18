## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2512` (`v3`: 825 · `v4`: 1516 · `v5`: 171)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,179,601.59` vs AEMO Baseline `A$970,558.84` (**+209,042.76**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,161,312.16` vs AEMO Baseline `A$951,832.34` (**+209,479.82**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,425.50` vs AEMO Baseline `A$35,286.74` (**-4,861.25**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,181,853.90` (`232.3 MWh`) vs AEMO Baseline `A$968,581.81` (`286.8 MWh`) (**+213,272.09**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.28 | 11.23 | -31.0% |
| QLD1 | 14.31 | 10.50 | -26.6% |
| SA1 | 42.57 | 35.83 | -15.8% |
| TAS1 | 15.53 | 12.03 | -22.5% |
| VIC1 | 15.73 | 12.67 | -19.4% |
