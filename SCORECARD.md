## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3377` (`v3`: 825 · `v4`: 1516 · `v5`: 1036)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,361,457.07` vs AEMO Baseline `A$1,109,931.52` (**+251,525.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,336,998.98` vs AEMO Baseline `A$1,085,738.33` (**+251,260.65**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,614.34` vs AEMO Baseline `A$43,428.90` (**-5,814.56**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,398,896.33` (`818.0 MWh`) vs AEMO Baseline `A$1,132,166.18` (`593.2 MWh`) (**+266,730.14**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.76 | 10.64 | -28.0% |
| QLD1 | 12.79 | 9.39 | -26.6% |
| SA1 | 34.45 | 28.72 | -16.6% |
| TAS1 | 14.84 | 11.54 | -22.2% |
| VIC1 | 15.73 | 12.08 | -23.2% |
