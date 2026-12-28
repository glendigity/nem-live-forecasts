## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5239` (`v3`: 825 · `v4`: 1516 · `v5`: 2898)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,124,686.82` vs AEMO Baseline `A$1,746,624.20` (**+378,062.62**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,086,332.33` vs AEMO Baseline `A$1,710,411.02` (**+375,921.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,170.58` vs AEMO Baseline `A$58,300.44` (**-7,129.86**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,126,240.77` (`245.4 MWh`) vs AEMO Baseline `A$1,761,209.08` (`382.0 MWh`) (**+365,031.69**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.46 | 9.39 | -24.6% |
| QLD1 | 10.55 | 7.93 | -24.9% |
| SA1 | 27.62 | 22.81 | -17.4% |
| TAS1 | 18.83 | 13.09 | -30.5% |
| VIC1 | 22.40 | 16.10 | -28.1% |
