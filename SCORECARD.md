## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3452` (`v3`: 825 · `v4`: 1516 · `v5`: 1111)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,494,092.66` vs AEMO Baseline `A$1,237,622.41` (**+256,470.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,468,845.19` vs AEMO Baseline `A$1,212,591.94` (**+256,253.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,588.95` vs AEMO Baseline `A$44,559.26` (**-5,970.32**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,491,393.80` (`354.4 MWh`) vs AEMO Baseline `A$1,247,083.86` (`414.9 MWh`) (**+244,309.94**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.60 | 10.55 | -27.7% |
| QLD1 | 12.62 | 9.32 | -26.2% |
| SA1 | 34.64 | 28.56 | -17.6% |
| TAS1 | 16.45 | 12.64 | -23.2% |
| VIC1 | 17.87 | 13.21 | -26.1% |
