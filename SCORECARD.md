## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5374` (`v3`: 825 · `v4`: 1516 · `v5`: 3033)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,152,098.50` vs AEMO Baseline `A$1,762,755.62` (**+389,342.88**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,112,760.95` vs AEMO Baseline `A$1,725,840.97` (**+386,919.98**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,028.99` vs AEMO Baseline `A$59,223.83` (**-7,194.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,144,194.22` (`334.9 MWh`) vs AEMO Baseline `A$1,782,693.01` (`476.9 MWh`) (**+361,501.20**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.34 | 9.36 | -24.1% |
| QLD1 | 10.54 | 7.95 | -24.6% |
| SA1 | 28.07 | 22.62 | -19.4% |
| TAS1 | 18.59 | 12.96 | -30.3% |
| VIC1 | 22.07 | 15.90 | -28.0% |
