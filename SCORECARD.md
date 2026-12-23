## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4153` (`v3`: 825 · `v4`: 1516 · `v5`: 1812)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,858,194.55` vs AEMO Baseline `A$1,562,031.10` (**+296,163.45**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,826,995.24` vs AEMO Baseline `A$1,531,564.58` (**+295,430.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,640.49` vs AEMO Baseline `A$51,778.01` (**-6,137.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,873,125.44` (`534.9 MWh`) vs AEMO Baseline `A$1,582,515.57` (`289.7 MWh`) (**+290,609.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.51 | 9.92 | -26.5% |
| QLD1 | 11.60 | 8.65 | -25.4% |
| SA1 | 32.88 | 27.20 | -17.3% |
| TAS1 | 19.51 | 13.77 | -29.4% |
| VIC1 | 25.40 | 18.21 | -28.3% |
