## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6107` (`v3`: 825 · `v4`: 1516 · `v5`: 3766)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,439,036.83` vs AEMO Baseline `A$2,036,452.42` (**+402,584.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,393,385.74` vs AEMO Baseline `A$1,993,546.18` (**+399,839.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,345.03` vs AEMO Baseline `A$70,164.76` (**-8,819.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,472,573.59` (`763.6 MWh`) vs AEMO Baseline `A$2,074,726.68` (`808.1 MWh`) (**+397,846.90**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.97 | 9.23 | -22.9% |
| QLD1 | 10.99 | 8.17 | -25.6% |
| SA1 | 26.67 | 21.67 | -18.7% |
| TAS1 | 19.71 | 13.66 | -30.7% |
| VIC1 | 22.91 | 16.46 | -28.2% |
