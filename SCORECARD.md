## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4094` (`v3`: 825 · `v4`: 1516 · `v5`: 1753)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,857,774.51` vs AEMO Baseline `A$1,558,156.11` (**+299,618.40**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,827,165.70` vs AEMO Baseline `A$1,527,890.83` (**+299,274.86**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,230.84` vs AEMO Baseline `A$51,341.26` (**-6,110.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,853,383.23` (`441.6 MWh`) vs AEMO Baseline `A$1,563,781.19` (`357.5 MWh`) (**+289,602.04**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.48 | 9.91 | -26.5% |
| QLD1 | 11.59 | 8.63 | -25.5% |
| SA1 | 32.93 | 27.21 | -17.4% |
| TAS1 | 19.49 | 13.81 | -29.1% |
| VIC1 | 25.64 | 18.37 | -28.3% |
