## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2925` (`v3`: 825 · `v4`: 1516 · `v5`: 584)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,280,905.73` vs AEMO Baseline `A$1,040,241.43` (**+240,664.30**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,259,903.34` vs AEMO Baseline `A$1,019,059.70` (**+240,843.64**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,026.44` vs AEMO Baseline `A$38,020.59` (**-4,994.15**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,294,742.39` (`530.8 MWh`) vs AEMO Baseline `A$1,081,587.37` (`811.3 MWh`) (**+213,155.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.69 | 11.10 | -29.3% |
| QLD1 | 13.58 | 10.03 | -26.1% |
| SA1 | 37.78 | 31.84 | -15.7% |
| TAS1 | 14.82 | 11.78 | -20.5% |
| VIC1 | 15.19 | 12.42 | -18.3% |
