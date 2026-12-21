## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3523` (`v3`: 825 · `v4`: 1516 · `v5`: 1182)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,500,116.54` vs AEMO Baseline `A$1,240,276.28` (**+259,840.26**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,474,644.87` vs AEMO Baseline `A$1,214,931.00` (**+259,713.88**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,759.43` vs AEMO Baseline `A$44,756.30` (**-5,996.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,516,322.78` (`311.9 MWh`) vs AEMO Baseline `A$1,268,638.12` (`374.4 MWh`) (**+247,684.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.46 | 10.41 | -28.0% |
| QLD1 | 12.42 | 9.18 | -26.0% |
| SA1 | 34.13 | 28.11 | -17.6% |
| TAS1 | 16.31 | 12.52 | -23.2% |
| VIC1 | 17.78 | 13.11 | -26.2% |
