## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3095` (`v3`: 825 · `v4`: 1516 · `v5`: 754)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,316,700.05` vs AEMO Baseline `A$1,087,117.69` (**+229,582.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,294,547.44` vs AEMO Baseline `A$1,064,787.17` (**+229,760.27**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,918.98` vs AEMO Baseline `A$39,076.52` (**-5,157.54**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,332,515.03` (`520.6 MWh`) vs AEMO Baseline `A$1,099,947.73` (`499.2 MWh`) (**+232,567.30**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.18 | 10.82 | -28.7% |
| QLD1 | 13.12 | 9.71 | -26.0% |
| SA1 | 35.98 | 30.39 | -15.5% |
| TAS1 | 15.15 | 11.83 | -22.0% |
| VIC1 | 15.83 | 12.55 | -20.7% |
