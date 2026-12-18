## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2566` (`v3`: 825 · `v4`: 1516 · `v5`: 225)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,201,656.16` vs AEMO Baseline `A$971,888.84` (**+229,767.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,182,813.39` vs AEMO Baseline `A$952,738.33` (**+230,075.06**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,043.75` vs AEMO Baseline `A$35,889.13` (**-4,845.39**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,200,957.75` (`518.4 MWh`) vs AEMO Baseline `A$979,776.82` (`596.6 MWh`) (**+221,180.94**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.40 | 11.44 | -30.3% |
| QLD1 | 14.59 | 10.64 | -27.1% |
| SA1 | 41.73 | 35.16 | -15.7% |
| TAS1 | 15.54 | 12.14 | -21.9% |
| VIC1 | 15.56 | 12.62 | -18.9% |
