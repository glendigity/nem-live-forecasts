## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5469` (`v3`: 825 · `v4`: 1516 · `v5`: 3128)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,189,476.29` vs AEMO Baseline `A$1,815,176.26` (**+374,300.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,149,399.06` vs AEMO Baseline `A$1,777,560.68` (**+371,838.38**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,305.90` vs AEMO Baseline `A$59,609.14` (**-7,303.24**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,182,731.86` (`221.7 MWh`) vs AEMO Baseline `A$1,819,917.96` (`235.5 MWh`) (**+362,813.89**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.26 | 9.31 | -24.1% |
| QLD1 | 10.46 | 7.91 | -24.4% |
| SA1 | 27.76 | 22.42 | -19.2% |
| TAS1 | 18.73 | 13.01 | -30.6% |
| VIC1 | 22.02 | 15.87 | -27.9% |
