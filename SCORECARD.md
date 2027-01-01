## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6345` (`v3`: 825 · `v4`: 1516 · `v5`: 4004)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,534,980.41` vs AEMO Baseline `A$2,093,923.50` (**+441,056.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,487,562.82` vs AEMO Baseline `A$2,049,731.44` (**+437,831.38**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,255.99` vs AEMO Baseline `A$72,135.49` (**-8,879.51**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,550,819.62` (`570.0 MWh`) vs AEMO Baseline `A$2,121,868.90` (`572.2 MWh`) (**+428,950.72**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.78 | 9.11 | -22.7% |
| QLD1 | 10.80 | 8.04 | -25.6% |
| SA1 | 26.55 | 21.47 | -19.1% |
| TAS1 | 19.31 | 13.49 | -30.1% |
| VIC1 | 22.35 | 16.06 | -28.1% |
