## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5428` (`v3`: 825 · `v4`: 1516 · `v5`: 3087)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,190,778.54` vs AEMO Baseline `A$1,814,250.54` (**+376,528.00**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,150,935.12` vs AEMO Baseline `A$1,776,870.63` (**+374,064.49**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,117.97` vs AEMO Baseline `A$59,429.61` (**-7,311.65**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,165,089.30` (`20.3 MWh`) vs AEMO Baseline `A$1,803,936.00` (`72.6 MWh`) (**+361,153.31**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.30 | 9.34 | -24.1% |
| QLD1 | 10.50 | 7.93 | -24.5% |
| SA1 | 27.93 | 22.52 | -19.4% |
| TAS1 | 18.57 | 12.95 | -30.3% |
| VIC1 | 22.17 | 15.97 | -27.9% |
