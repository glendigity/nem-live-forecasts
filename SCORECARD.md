## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3440` (`v3`: 825 · `v4`: 1516 · `v5`: 1099)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,479,526.26` vs AEMO Baseline `A$1,233,023.01` (**+246,503.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,454,409.63` vs AEMO Baseline `A$1,208,100.87` (**+246,308.76**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,591.93` vs AEMO Baseline `A$44,535.55` (**-5,943.62**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,490,534.11` (`479.6 MWh`) vs AEMO Baseline `A$1,241,643.27` (`432.1 MWh`) (**+248,890.84**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.62 | 10.57 | -27.7% |
| QLD1 | 12.65 | 9.34 | -26.2% |
| SA1 | 34.69 | 28.61 | -17.5% |
| TAS1 | 16.49 | 12.65 | -23.3% |
| VIC1 | 17.82 | 13.20 | -25.9% |
