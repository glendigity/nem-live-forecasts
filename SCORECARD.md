## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3143` (`v3`: 825 · `v4`: 1516 · `v5`: 802)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,321,414.22` vs AEMO Baseline `A$1,083,455.37` (**+237,958.84**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,298,683.85` vs AEMO Baseline `A$1,060,562.82` (**+238,121.03**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$35,836.01` vs AEMO Baseline `A$41,011.12` (**-5,175.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,366,985.72` (`835.9 MWh`) vs AEMO Baseline `A$1,129,495.16` (`783.3 MWh`) (**+237,490.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.12 | 10.82 | -28.4% |
| QLD1 | 13.06 | 9.70 | -25.7% |
| SA1 | 35.80 | 30.14 | -15.8% |
| TAS1 | 15.27 | 11.88 | -22.2% |
| VIC1 | 16.30 | 12.52 | -23.2% |
