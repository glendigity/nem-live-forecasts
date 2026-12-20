## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3089` (`v3`: 825 · `v4`: 1516 · `v5`: 748)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,309,161.44` vs AEMO Baseline `A$1,082,561.95` (**+226,599.49**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,287,100.49` vs AEMO Baseline `A$1,060,281.42` (**+226,819.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,862.57` vs AEMO Baseline `A$39,019.61` (**-5,157.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,324,601.29` (`436.1 MWh`) vs AEMO Baseline `A$1,095,587.32` (`469.8 MWh`) (**+229,013.97**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.19 | 10.83 | -28.7% |
| QLD1 | 13.13 | 9.72 | -25.9% |
| SA1 | 36.03 | 30.44 | -15.5% |
| TAS1 | 14.91 | 11.69 | -21.6% |
| VIC1 | 15.52 | 12.39 | -20.1% |
