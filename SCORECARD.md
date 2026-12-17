## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2479` (`v3`: 825 · `v4`: 1516 · `v5`: 138)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,173,791.19` vs AEMO Baseline `A$954,960.55` (**+218,830.63**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,155,585.09` vs AEMO Baseline `A$936,498.64` (**+219,086.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,057.88` vs AEMO Baseline `A$34,944.45` (**-4,886.58**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,177,747.69` (`155.5 MWh`) vs AEMO Baseline `A$961,148.46` (`155.7 MWh`) (**+216,599.23**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.42 | 11.29 | -31.3% |
| QLD1 | 14.32 | 10.52 | -26.5% |
| SA1 | 42.95 | 36.14 | -15.9% |
| TAS1 | 15.58 | 12.04 | -22.7% |
| VIC1 | 15.82 | 12.71 | -19.7% |
