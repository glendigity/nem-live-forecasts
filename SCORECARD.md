## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4860` (`v3`: 825 · `v4`: 1516 · `v5`: 2519)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,956,930.14` vs AEMO Baseline `A$1,622,914.79` (**+334,015.35**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,921,914.29` vs AEMO Baseline `A$1,589,366.75` (**+332,547.54**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,247.32` vs AEMO Baseline `A$55,460.30` (**-6,212.98**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,994,710.47` (`732.2 MWh`) vs AEMO Baseline `A$1,673,505.68` (`793.9 MWh`) (**+321,204.79**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.72 | 9.54 | -25.0% |
| QLD1 | 10.76 | 8.05 | -25.2% |
| SA1 | 28.89 | 23.99 | -17.0% |
| TAS1 | 19.55 | 13.42 | -31.3% |
| VIC1 | 23.38 | 16.78 | -28.2% |
