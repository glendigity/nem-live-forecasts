## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4118` (`v3`: 825 · `v4`: 1516 · `v5`: 1777)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,860,091.43` vs AEMO Baseline `A$1,561,256.53` (**+298,834.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,829,306.56` vs AEMO Baseline `A$1,530,907.92` (**+298,398.64**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,391.61` vs AEMO Baseline `A$51,532.04` (**-6,140.43**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,861,463.92` (`284.1 MWh`) vs AEMO Baseline `A$1,571,018.95` (`267.1 MWh`) (**+290,444.97**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.45 | 9.87 | -26.6% |
| QLD1 | 11.55 | 8.61 | -25.5% |
| SA1 | 32.76 | 27.07 | -17.4% |
| TAS1 | 19.55 | 13.80 | -29.4% |
| VIC1 | 25.50 | 18.28 | -28.3% |
