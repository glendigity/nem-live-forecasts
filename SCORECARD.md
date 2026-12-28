## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5356` (`v3`: 825 · `v4`: 1516 · `v5`: 3015)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,138,151.98` vs AEMO Baseline `A$1,758,056.08` (**+380,095.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,098,931.10` vs AEMO Baseline `A$1,721,199.76` (**+377,731.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,997.02` vs AEMO Baseline `A$59,167.23` (**-7,170.21**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,143,746.10` (`428.0 MWh`) vs AEMO Baseline `A$1,781,671.49` (`506.7 MWh`) (**+362,074.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.35 | 9.38 | -24.1% |
| QLD1 | 10.54 | 7.95 | -24.6% |
| SA1 | 28.12 | 22.68 | -19.4% |
| TAS1 | 18.62 | 12.97 | -30.3% |
| VIC1 | 22.11 | 15.93 | -28.0% |
