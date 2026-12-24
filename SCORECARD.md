## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4158` (`v3`: 825 · `v4`: 1516 · `v5`: 1817)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,857,980.49` vs AEMO Baseline `A$1,562,006.69` (**+295,973.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,826,756.18` vs AEMO Baseline `A$1,531,531.83` (**+295,224.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,663.94` vs AEMO Baseline `A$51,801.57` (**-6,137.63**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,873,440.30` (`557.9 MWh`) vs AEMO Baseline `A$1,582,198.50` (`297.4 MWh`) (**+291,241.80**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.54 | 9.96 | -26.4% |
| QLD1 | 11.60 | 8.65 | -25.4% |
| SA1 | 32.84 | 27.17 | -17.3% |
| TAS1 | 19.50 | 13.76 | -29.4% |
| VIC1 | 25.38 | 18.20 | -28.3% |
