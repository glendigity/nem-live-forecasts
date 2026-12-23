## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4112` (`v3`: 825 · `v4`: 1516 · `v5`: 1771)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,859,739.89` vs AEMO Baseline `A$1,559,992.95` (**+299,746.94**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,829,021.69` vs AEMO Baseline `A$1,529,694.34` (**+299,327.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,328.51` vs AEMO Baseline `A$51,461.56` (**-6,133.06**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,858,993.05` (`339.6 MWh`) vs AEMO Baseline `A$1,568,903.38` (`321.4 MWh`) (**+290,089.67**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.45 | 9.88 | -26.6% |
| QLD1 | 11.56 | 8.61 | -25.5% |
| SA1 | 32.80 | 27.11 | -17.4% |
| TAS1 | 19.53 | 13.79 | -29.4% |
| VIC1 | 25.54 | 18.30 | -28.3% |
