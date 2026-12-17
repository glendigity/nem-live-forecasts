## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2462` (`v3`: 825 · `v4`: 1516 · `v5`: 121)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,178,293.52` vs AEMO Baseline `A$953,123.61` (**+225,169.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,160,238.06` vs AEMO Baseline `A$934,770.03` (**+225,468.03**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,936.65` vs AEMO Baseline `A$34,800.84` (**-4,864.19**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,177,460.44` (`84.8 MWh`) vs AEMO Baseline `A$960,474.37` (`189.6 MWh`) (**+216,986.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.50 | 11.31 | -31.5% |
| QLD1 | 14.40 | 10.57 | -26.6% |
| SA1 | 43.18 | 36.31 | -15.9% |
| TAS1 | 15.63 | 12.06 | -22.8% |
| VIC1 | 15.88 | 12.76 | -19.7% |
