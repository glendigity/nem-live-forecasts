## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3494` (`v3`: 825 · `v4`: 1516 · `v5`: 1153)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,499,300.59` vs AEMO Baseline `A$1,235,479.54` (**+263,821.05**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,473,921.43` vs AEMO Baseline `A$1,210,316.98` (**+263,604.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,719.30` vs AEMO Baseline `A$44,714.15` (**-5,994.85**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,503,266.80` (`295.2 MWh`) vs AEMO Baseline `A$1,256,619.31` (`438.9 MWh`) (**+246,647.49**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.51 | 10.47 | -27.9% |
| QLD1 | 12.51 | 9.25 | -26.1% |
| SA1 | 34.36 | 28.28 | -17.7% |
| TAS1 | 16.34 | 12.54 | -23.2% |
| VIC1 | 17.81 | 13.15 | -26.1% |
