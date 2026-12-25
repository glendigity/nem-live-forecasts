## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4473` (`v3`: 825 · `v4`: 1516 · `v5`: 2132)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,906,143.61` vs AEMO Baseline `A$1,595,715.57` (**+310,428.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,873,314.85` vs AEMO Baseline `A$1,563,881.74` (**+309,433.10**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,266.98` vs AEMO Baseline `A$53,393.36` (**-6,126.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,921,788.73` (`615.8 MWh`) vs AEMO Baseline `A$1,617,297.05` (`501.0 MWh`) (**+304,491.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.15 | 9.81 | -25.4% |
| QLD1 | 11.21 | 8.36 | -25.4% |
| SA1 | 30.92 | 25.65 | -17.0% |
| TAS1 | 19.46 | 13.75 | -29.3% |
| VIC1 | 24.84 | 17.80 | -28.3% |
