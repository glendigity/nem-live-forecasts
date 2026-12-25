## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4636` (`v3`: 825 · `v4`: 1516 · `v5`: 2295)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,918,677.22` vs AEMO Baseline `A$1,601,332.50` (**+317,344.72**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,885,281.79` vs AEMO Baseline `A$1,569,023.68` (**+316,258.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,146.13` vs AEMO Baseline `A$54,275.83` (**-6,129.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,938,643.20` (`703.5 MWh`) vs AEMO Baseline `A$1,631,249.78` (`654.7 MWh`) (**+307,393.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.98 | 9.70 | -25.3% |
| QLD1 | 11.01 | 8.21 | -25.4% |
| SA1 | 29.97 | 24.88 | -17.0% |
| TAS1 | 19.25 | 13.60 | -29.4% |
| VIC1 | 24.20 | 17.33 | -28.4% |
