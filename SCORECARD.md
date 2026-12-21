## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3382` (`v3`: 825 · `v4`: 1516 · `v5`: 1041)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,354,626.74` vs AEMO Baseline `A$1,101,859.32` (**+252,767.42**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,330,067.18` vs AEMO Baseline `A$1,077,557.79` (**+252,509.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,060.64` vs AEMO Baseline `A$43,874.77` (**-5,814.13**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,400,266.24` (`911.6 MWh`) vs AEMO Baseline `A$1,134,599.79` (`693.1 MWh`) (**+265,666.45**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.75 | 10.64 | -27.9% |
| QLD1 | 12.78 | 9.40 | -26.5% |
| SA1 | 34.48 | 28.70 | -16.8% |
| TAS1 | 14.83 | 11.53 | -22.2% |
| VIC1 | 15.72 | 12.08 | -23.2% |
