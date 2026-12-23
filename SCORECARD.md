## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4136` (`v3`: 825 · `v4`: 1516 · `v5`: 1795)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,860,161.37` vs AEMO Baseline `A$1,562,128.31` (**+298,033.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,829,151.45` vs AEMO Baseline `A$1,531,711.79` (**+297,439.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,517.98` vs AEMO Baseline `A$51,659.35` (**-6,141.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,870,082.40` (`386.2 MWh`) vs AEMO Baseline `A$1,577,929.57` (`260.4 MWh`) (**+292,152.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.46 | 9.89 | -26.5% |
| QLD1 | 11.56 | 8.62 | -25.4% |
| SA1 | 33.00 | 27.29 | -17.3% |
| TAS1 | 19.51 | 13.78 | -29.4% |
| VIC1 | 25.43 | 18.23 | -28.3% |
