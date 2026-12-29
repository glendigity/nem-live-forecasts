## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5526` (`v3`: 825 · `v4`: 1516 · `v5`: 3185)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,201,332.73` vs AEMO Baseline `A$1,828,056.68` (**+373,276.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,160,926.09` vs AEMO Baseline `A$1,790,156.29` (**+370,769.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,629.98` vs AEMO Baseline `A$60,161.32` (**-7,531.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,208,622.52` (`374.9 MWh`) vs AEMO Baseline `A$1,833,147.46` (`280.7 MWh`) (**+375,475.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.20 | 9.27 | -24.0% |
| QLD1 | 10.42 | 7.88 | -24.4% |
| SA1 | 27.92 | 22.56 | -19.2% |
| TAS1 | 19.09 | 13.19 | -30.9% |
| VIC1 | 22.21 | 16.00 | -28.0% |
