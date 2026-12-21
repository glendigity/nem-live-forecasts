## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3569` (`v3`: 825 · `v4`: 1516 · `v5`: 1228)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,511,106.08` vs AEMO Baseline `A$1,260,382.16` (**+250,723.93**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,485,263.17` vs AEMO Baseline `A$1,234,614.37` (**+250,648.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,957.10` vs AEMO Baseline `A$44,918.97` (**-5,961.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,516,708.41` (`327.2 MWh`) vs AEMO Baseline `A$1,266,238.97` (`250.6 MWh`) (**+250,469.44**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.39 | 10.32 | -28.3% |
| QLD1 | 12.31 | 9.11 | -26.0% |
| SA1 | 33.79 | 27.82 | -17.7% |
| TAS1 | 16.28 | 12.53 | -23.1% |
| VIC1 | 17.72 | 13.07 | -26.2% |
