## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5227` (`v3`: 825 · `v4`: 1516 · `v5`: 2886)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,124,709.00` vs AEMO Baseline `A$1,745,824.11` (**+378,884.88**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,086,404.51` vs AEMO Baseline `A$1,709,660.94` (**+376,743.57**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,136.82` vs AEMO Baseline `A$58,266.76` (**-7,129.93**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,124,772.63` (`199.3 MWh`) vs AEMO Baseline `A$1,761,540.29` (`335.9 MWh`) (**+363,232.34**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.47 | 9.40 | -24.7% |
| QLD1 | 10.55 | 7.93 | -24.9% |
| SA1 | 27.64 | 22.85 | -17.3% |
| TAS1 | 18.85 | 13.11 | -30.5% |
| VIC1 | 22.43 | 16.13 | -28.1% |
