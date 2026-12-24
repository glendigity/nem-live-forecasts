## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4186` (`v3`: 825 · `v4`: 1516 · `v5`: 1845)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,856,162.92` vs AEMO Baseline `A$1,562,868.88` (**+293,294.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,824,846.69` vs AEMO Baseline `A$1,532,377.36` (**+292,469.33**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,806.54` vs AEMO Baseline `A$51,944.80` (**-6,138.25**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,879,034.85` (`626.0 MWh`) vs AEMO Baseline `A$1,578,157.47` (`279.3 MWh`) (**+300,877.38**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.53 | 9.97 | -26.4% |
| QLD1 | 11.59 | 8.63 | -25.6% |
| SA1 | 32.63 | 27.00 | -17.3% |
| TAS1 | 19.43 | 13.71 | -29.5% |
| VIC1 | 25.25 | 18.11 | -28.3% |
