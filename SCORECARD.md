## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3879` (`v3`: 825 · `v4`: 1516 · `v5`: 1538)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,821,895.57` vs AEMO Baseline `A$1,541,862.41` (**+280,033.16**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,792,340.42` vs AEMO Baseline `A$1,512,715.53` (**+279,624.89**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,389.77` vs AEMO Baseline `A$50,464.86` (**-6,075.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,843,364.08` (`496.5 MWh`) vs AEMO Baseline `A$1,556,759.81` (`195.9 MWh`) (**+286,604.27**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.74 | 10.00 | -27.2% |
| QLD1 | 11.80 | 8.77 | -25.7% |
| SA1 | 34.48 | 28.42 | -17.6% |
| TAS1 | 17.82 | 13.93 | -21.9% |
| VIC1 | 26.86 | 19.16 | -28.7% |
