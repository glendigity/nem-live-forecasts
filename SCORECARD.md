## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3596` (`v3`: 825 · `v4`: 1516 · `v5`: 1255)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,515,478.57` vs AEMO Baseline `A$1,268,211.86` (**+247,266.71**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,489,268.99` vs AEMO Baseline `A$1,242,116.99` (**+247,152.00**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,195.99` vs AEMO Baseline `A$45,154.63` (**-5,958.64**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,531,426.58` (`498.1 MWh`) vs AEMO Baseline `A$1,278,835.07` (`313.9 MWh`) (**+252,591.50**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.33 | 10.29 | -28.2% |
| QLD1 | 12.25 | 9.07 | -25.9% |
| SA1 | 33.60 | 27.68 | -17.6% |
| TAS1 | 16.50 | 12.68 | -23.1% |
| VIC1 | 18.26 | 13.27 | -27.3% |
