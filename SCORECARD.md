## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4124` (`v3`: 825 · `v4`: 1516 · `v5`: 1783)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,858,527.62` vs AEMO Baseline `A$1,561,738.15` (**+296,789.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,827,638.99` vs AEMO Baseline `A$1,531,354.95` (**+296,284.04**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,437.17` vs AEMO Baseline `A$51,578.33` (**-6,141.16**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,861,642.98` (`322.0 MWh`) vs AEMO Baseline `A$1,570,455.97` (`246.3 MWh`) (**+291,187.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.45 | 9.88 | -26.5% |
| QLD1 | 11.55 | 8.61 | -25.4% |
| SA1 | 32.76 | 27.08 | -17.3% |
| TAS1 | 19.54 | 13.78 | -29.5% |
| VIC1 | 25.47 | 18.26 | -28.3% |
