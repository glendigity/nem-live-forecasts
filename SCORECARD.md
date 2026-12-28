## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5463` (`v3`: 825 · `v4`: 1516 · `v5`: 3122)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,189,476.31` vs AEMO Baseline `A$1,814,473.65` (**+375,002.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,149,400.81` vs AEMO Baseline `A$1,776,866.66` (**+372,534.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,277.44` vs AEMO Baseline `A$59,582.57` (**-7,305.13**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,178,348.73` (`220.1 MWh`) vs AEMO Baseline `A$1,816,198.84` (`244.3 MWh`) (**+362,149.88**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.26 | 9.31 | -24.1% |
| QLD1 | 10.47 | 7.91 | -24.4% |
| SA1 | 27.79 | 22.43 | -19.3% |
| TAS1 | 18.67 | 12.99 | -30.4% |
| VIC1 | 22.04 | 15.89 | -27.9% |
