## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4317` (`v3`: 825 · `v4`: 1516 · `v5`: 1976)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,882,795.18` vs AEMO Baseline `A$1,578,040.85` (**+304,754.33**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,850,740.45` vs AEMO Baseline `A$1,546,975.16` (**+303,765.28**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,417.22` vs AEMO Baseline `A$52,566.79` (**-6,149.57**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,899,883.60` (`604.5 MWh`) vs AEMO Baseline `A$1,600,155.09` (`628.9 MWh`) (**+299,728.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.29 | 9.82 | -26.1% |
| QLD1 | 11.48 | 8.52 | -25.8% |
| SA1 | 31.78 | 26.31 | -17.2% |
| TAS1 | 19.26 | 13.70 | -28.9% |
| VIC1 | 24.90 | 17.91 | -28.1% |
