## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3709` (`v3`: 825 · `v4`: 1516 · `v5`: 1368)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,760,485.08` vs AEMO Baseline `A$1,469,462.10` (**+291,022.97**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,732,395.84` vs AEMO Baseline `A$1,441,531.29` (**+290,864.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,657.09` vs AEMO Baseline `A$48,641.42` (**-5,984.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,778,601.56` (`586.4 MWh`) vs AEMO Baseline `A$1,497,205.06` (`595.2 MWh`) (**+281,396.49**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.07 | 10.21 | -27.5% |
| QLD1 | 12.04 | 8.94 | -25.7% |
| SA1 | 35.47 | 29.16 | -17.8% |
| TAS1 | 17.91 | 14.01 | -21.8% |
| VIC1 | 27.23 | 19.38 | -28.8% |
