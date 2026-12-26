## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4872` (`v3`: 825 · `v4`: 1516 · `v5`: 2531)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,958,427.82` vs AEMO Baseline `A$1,622,914.79` (**+335,513.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,923,395.30` vs AEMO Baseline `A$1,589,366.75` (**+334,028.55**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,279.00` vs AEMO Baseline `A$55,495.21` (**-6,216.21**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,994,454.62` (`714.1 MWh`) vs AEMO Baseline `A$1,673,290.10` (`793.9 MWh`) (**+321,164.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.69 | 9.52 | -25.0% |
| QLD1 | 10.75 | 8.04 | -25.2% |
| SA1 | 28.85 | 23.95 | -17.0% |
| TAS1 | 19.51 | 13.40 | -31.3% |
| VIC1 | 23.33 | 16.75 | -28.2% |
