## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5416` (`v3`: 825 · `v4`: 1516 · `v5`: 3075)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,188,505.58` vs AEMO Baseline `A$1,813,457.26` (**+375,048.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,148,724.89` vs AEMO Baseline `A$1,776,122.17` (**+372,602.72**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,089.87` vs AEMO Baseline `A$59,398.81` (**-7,308.94**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,164,554.22` (`54.9 MWh`) vs AEMO Baseline `A$1,801,825.29` (`87.7 MWh`) (**+362,728.94**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.31 | 9.34 | -24.1% |
| QLD1 | 10.51 | 7.93 | -24.5% |
| SA1 | 27.98 | 22.53 | -19.5% |
| TAS1 | 18.60 | 12.97 | -30.3% |
| VIC1 | 22.19 | 16.00 | -27.9% |
