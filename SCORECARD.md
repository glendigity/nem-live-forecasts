## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4387` (`v3`: 825 · `v4`: 1516 · `v5`: 2046)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,890,591.39` vs AEMO Baseline `A$1,582,481.53` (**+308,109.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,858,153.32` vs AEMO Baseline `A$1,550,899.18` (**+307,254.14**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,671.06` vs AEMO Baseline `A$52,795.43` (**-6,124.38**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,901,496.73` (`255.6 MWh`) vs AEMO Baseline `A$1,601,269.64` (`269.2 MWh`) (**+300,227.10**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.20 | 9.76 | -26.1% |
| QLD1 | 11.40 | 8.47 | -25.7% |
| SA1 | 31.38 | 25.98 | -17.2% |
| TAS1 | 19.13 | 13.62 | -28.8% |
| VIC1 | 24.65 | 17.74 | -28.0% |
