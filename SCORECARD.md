## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3855` (`v3`: 825 · `v4`: 1516 · `v5`: 1514)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,829,817.49` vs AEMO Baseline `A$1,545,372.06` (**+284,445.43**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,800,624.06` vs AEMO Baseline `A$1,516,415.18` (**+284,208.88**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,258.96` vs AEMO Baseline `A$50,334.65` (**-6,075.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,833,014.81` (`224.9 MWh`) vs AEMO Baseline `A$1,543,100.18` (`50.9 MWh`) (**+289,914.64**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.78 | 10.01 | -27.4% |
| QLD1 | 11.83 | 8.79 | -25.7% |
| SA1 | 34.65 | 28.57 | -17.5% |
| TAS1 | 17.68 | 13.88 | -21.5% |
| VIC1 | 26.96 | 19.23 | -28.7% |
