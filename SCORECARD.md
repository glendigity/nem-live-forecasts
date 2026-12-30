## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5787` (`v3`: 825 · `v4`: 1516 · `v5`: 3446)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,335,583.71` vs AEMO Baseline `A$1,943,876.18` (**+391,707.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,292,642.73` vs AEMO Baseline `A$1,903,636.06` (**+389,006.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,914.98` vs AEMO Baseline `A$65,519.20` (**-8,604.22**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,337,131.22` (`275.5 MWh`) vs AEMO Baseline `A$1,953,673.29` (`233.0 MWh`) (**+383,457.93**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.07 | 9.25 | -23.4% |
| QLD1 | 10.73 | 8.05 | -25.0% |
| SA1 | 27.47 | 22.21 | -19.2% |
| TAS1 | 20.08 | 13.74 | -31.6% |
| VIC1 | 23.66 | 17.00 | -28.1% |
