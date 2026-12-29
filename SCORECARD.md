## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5515` (`v3`: 825 · `v4`: 1516 · `v5`: 3174)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,197,681.29` vs AEMO Baseline `A$1,824,805.09` (**+372,876.19**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,157,342.78` vs AEMO Baseline `A$1,787,004.71` (**+370,338.08**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,587.19` vs AEMO Baseline `A$60,005.37` (**-7,418.18**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,199,621.54` (`379.0 MWh`) vs AEMO Baseline `A$1,835,431.02` (`238.7 MWh`) (**+364,190.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.21 | 9.28 | -24.0% |
| QLD1 | 10.42 | 7.88 | -24.4% |
| SA1 | 27.96 | 22.60 | -19.2% |
| TAS1 | 19.01 | 13.13 | -30.9% |
| VIC1 | 22.13 | 15.93 | -28.0% |
