## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4969` (`v3`: 825 · `v4`: 1516 · `v5`: 2628)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,020,989.88` vs AEMO Baseline `A$1,676,740.54` (**+344,249.35**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,984,893.17` vs AEMO Baseline `A$1,642,437.69` (**+342,455.48**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,551.83` vs AEMO Baseline `A$55,986.45` (**-6,434.62**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,034,445.00` (`295.6 MWh`) vs AEMO Baseline `A$1,698,424.14` (`175.8 MWh`) (**+336,020.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.59 | 9.45 | -24.9% |
| QLD1 | 10.66 | 7.97 | -25.2% |
| SA1 | 28.47 | 23.60 | -17.1% |
| TAS1 | 19.28 | 13.28 | -31.1% |
| VIC1 | 23.02 | 16.55 | -28.1% |
