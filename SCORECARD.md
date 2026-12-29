## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5684` (`v3`: 825 · `v4`: 1516 · `v5`: 3343)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,338,065.69` vs AEMO Baseline `A$1,944,579.96` (**+393,485.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,295,409.35` vs AEMO Baseline `A$1,904,521.95` (**+390,887.40**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,170.90` vs AEMO Baseline `A$64,146.50` (**-7,975.59**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,323,334.43` (`274.4 MWh`) vs AEMO Baseline `A$1,942,215.65` (`293.8 MWh`) (**+381,118.78**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.18 | 9.29 | -23.7% |
| QLD1 | 10.82 | 8.12 | -25.0% |
| SA1 | 27.55 | 22.25 | -19.3% |
| TAS1 | 19.78 | 13.67 | -30.9% |
| VIC1 | 24.03 | 17.26 | -28.2% |
