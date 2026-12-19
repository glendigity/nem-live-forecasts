## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3003` (`v3`: 825 · `v4`: 1516 · `v5`: 662)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,308,605.39` vs AEMO Baseline `A$1,075,479.32` (**+233,126.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,287,018.19` vs AEMO Baseline `A$1,053,689.26` (**+233,328.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,347.68` vs AEMO Baseline `A$38,484.65` (**-5,136.97**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,315,832.35` (`63.7 MWh`) vs AEMO Baseline `A$1,088,811.94` (`218.3 MWh`) (**+227,020.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.44 | 10.92 | -29.3% |
| QLD1 | 13.32 | 9.85 | -26.1% |
| SA1 | 36.97 | 31.19 | -15.7% |
| TAS1 | 14.65 | 11.64 | -20.6% |
| VIC1 | 15.15 | 12.32 | -18.7% |
