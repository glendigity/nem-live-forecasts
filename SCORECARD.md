## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3946` (`v3`: 825 · `v4`: 1516 · `v5`: 1605)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,825,637.57` vs AEMO Baseline `A$1,534,636.18` (**+291,001.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,795,664.51` vs AEMO Baseline `A$1,504,905.71` (**+290,758.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,694.70` vs AEMO Baseline `A$50,779.35` (**-6,084.66**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,854,834.84` (`647.7 MWh`) vs AEMO Baseline `A$1,562,319.28` (`566.8 MWh`) (**+292,515.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.75 | 10.07 | -26.7% |
| QLD1 | 11.80 | 8.78 | -25.6% |
| SA1 | 33.97 | 28.01 | -17.5% |
| TAS1 | 17.93 | 13.86 | -22.7% |
| VIC1 | 26.52 | 18.96 | -28.5% |
