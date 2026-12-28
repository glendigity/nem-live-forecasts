## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5440` (`v3`: 825 · `v4`: 1516 · `v5`: 3099)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,190,563.65` vs AEMO Baseline `A$1,814,071.07` (**+376,492.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,150,703.57` vs AEMO Baseline `A$1,776,667.42` (**+374,036.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,223.25` vs AEMO Baseline `A$59,535.13` (**-7,311.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,175,996.57` (`35.7 MWh`) vs AEMO Baseline `A$1,813,969.31` (`80.2 MWh`) (**+362,027.26**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.29 | 9.33 | -24.1% |
| QLD1 | 10.49 | 7.92 | -24.5% |
| SA1 | 27.89 | 22.50 | -19.3% |
| TAS1 | 18.56 | 12.94 | -30.3% |
| VIC1 | 22.13 | 15.95 | -27.9% |
