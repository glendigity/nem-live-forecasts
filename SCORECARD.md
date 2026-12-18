## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2688` (`v3`: 825 · `v4`: 1516 · `v5`: 347)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,242,398.01` vs AEMO Baseline `A$1,015,360.82` (**+227,037.19**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,222,725.47` vs AEMO Baseline `A$995,496.56` (**+227,228.91**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,501.51` vs AEMO Baseline `A$36,493.48` (**-4,991.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,216,845.84` (`66.4 MWh`) vs AEMO Baseline `A$999,715.89` (`123.4 MWh`) (**+217,129.96**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.23 | 11.28 | -30.5% |
| QLD1 | 14.24 | 10.40 | -27.0% |
| SA1 | 40.40 | 33.90 | -16.1% |
| TAS1 | 15.34 | 11.97 | -21.9% |
| VIC1 | 15.56 | 12.53 | -19.5% |
