## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5177` (`v3`: 825 · `v4`: 1516 · `v5`: 2836)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,102,550.64` vs AEMO Baseline `A$1,726,370.91` (**+376,179.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,064,734.94` vs AEMO Baseline `A$1,690,591.07` (**+374,143.87**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,946.17` vs AEMO Baseline `A$57,991.37` (**-7,045.20**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,087,672.76` (`244.6 MWh`) vs AEMO Baseline `A$1,745,487.34` (`467.4 MWh`) (**+342,185.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.48 | 9.41 | -24.6% |
| QLD1 | 10.57 | 7.94 | -24.9% |
| SA1 | 27.82 | 23.02 | -17.3% |
| TAS1 | 18.91 | 13.13 | -30.6% |
| VIC1 | 22.53 | 16.22 | -28.0% |
