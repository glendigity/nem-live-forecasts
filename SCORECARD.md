## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4341` (`v3`: 825 · `v4`: 1516 · `v5`: 2000)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,886,688.27` vs AEMO Baseline `A$1,579,680.90` (**+307,007.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,854,541.87` vs AEMO Baseline `A$1,548,590.21` (**+305,951.65**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,509.62` vs AEMO Baseline `A$52,660.38` (**-6,150.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,899,627.93` (`505.1 MWh`) vs AEMO Baseline `A$1,603,605.25` (`601.8 MWh`) (**+296,022.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.25 | 9.79 | -26.1% |
| QLD1 | 11.43 | 8.49 | -25.8% |
| SA1 | 31.65 | 26.20 | -17.2% |
| TAS1 | 19.25 | 13.71 | -28.8% |
| VIC1 | 24.84 | 17.88 | -28.0% |
