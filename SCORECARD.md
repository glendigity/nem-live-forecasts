## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4742` (`v3`: 825 · `v4`: 1516 · `v5`: 2401)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,934,690.58` vs AEMO Baseline `A$1,613,584.55` (**+321,106.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,900,546.79` vs AEMO Baseline `A$1,580,721.32` (**+319,825.48**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,596.07` vs AEMO Baseline `A$54,779.06` (**-6,182.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,949,142.86` (`597.0 MWh`) vs AEMO Baseline `A$1,635,500.37` (`547.1 MWh`) (**+313,642.49**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.81 | 9.59 | -25.2% |
| QLD1 | 10.83 | 8.09 | -25.3% |
| SA1 | 29.40 | 24.40 | -17.0% |
| TAS1 | 19.66 | 13.53 | -31.2% |
| VIC1 | 23.76 | 17.05 | -28.3% |
