## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2601` (`v3`: 825 · `v4`: 1516 · `v5`: 260)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,208,718.13` vs AEMO Baseline `A$971,038.66` (**+237,679.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,189,602.07` vs AEMO Baseline `A$951,713.16` (**+237,888.91**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,264.19` vs AEMO Baseline `A$36,160.91` (**-4,896.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,214,611.08` (`553.0 MWh`) vs AEMO Baseline `A$993,620.47` (`691.0 MWh`) (**+220,990.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.42 | 11.47 | -30.1% |
| QLD1 | 14.57 | 10.61 | -27.2% |
| SA1 | 41.23 | 34.74 | -15.7% |
| TAS1 | 15.50 | 12.10 | -22.0% |
| VIC1 | 15.48 | 12.57 | -18.8% |
