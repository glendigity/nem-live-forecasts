## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6289` (`v3`: 825 · `v4`: 1516 · `v5`: 3948)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,508,404.81` vs AEMO Baseline `A$2,077,330.84` (**+431,073.97**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,461,501.43` vs AEMO Baseline `A$2,033,553.98` (**+427,947.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,908.28` vs AEMO Baseline `A$71,789.71` (**-8,881.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,524,409.71` (`162.8 MWh`) vs AEMO Baseline `A$2,105,343.69` (`306.5 MWh`) (**+419,066.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.86 | 9.16 | -22.8% |
| QLD1 | 10.88 | 8.09 | -25.6% |
| SA1 | 26.34 | 21.39 | -18.8% |
| TAS1 | 19.38 | 13.49 | -30.4% |
| VIC1 | 22.50 | 16.16 | -28.2% |
