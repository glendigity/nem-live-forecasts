## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5380` (`v3`: 825 · `v4`: 1516 · `v5`: 3039)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,157,083.55` vs AEMO Baseline `A$1,765,780.59` (**+391,302.95**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,117,706.83` vs AEMO Baseline `A$1,728,840.95` (**+388,865.89**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,034.08` vs AEMO Baseline `A$59,239.80` (**-7,205.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,145,311.67` (`292.4 MWh`) vs AEMO Baseline `A$1,782,272.94` (`449.7 MWh`) (**+363,038.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.34 | 9.36 | -24.1% |
| QLD1 | 10.53 | 7.95 | -24.5% |
| SA1 | 28.05 | 22.61 | -19.4% |
| TAS1 | 18.57 | 12.95 | -30.3% |
| VIC1 | 22.05 | 15.89 | -28.0% |
