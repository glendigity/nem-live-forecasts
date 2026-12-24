## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4220` (`v3`: 825 · `v4`: 1516 · `v5`: 1879)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,867,481.18` vs AEMO Baseline `A$1,574,439.12` (**+293,042.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,835,902.92` vs AEMO Baseline `A$1,543,655.79` (**+292,247.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,047.16` vs AEMO Baseline `A$52,190.68` (**-6,143.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,887,908.54` (`717.1 MWh`) vs AEMO Baseline `A$1,588,484.16` (`435.5 MWh`) (**+299,424.38**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.49 | 9.97 | -26.1% |
| QLD1 | 11.58 | 8.62 | -25.5% |
| SA1 | 32.39 | 26.82 | -17.2% |
| TAS1 | 19.42 | 13.73 | -29.3% |
| VIC1 | 25.19 | 18.10 | -28.2% |
