## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3982` (`v3`: 825 · `v4`: 1516 · `v5`: 1641)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,832,021.19` vs AEMO Baseline `A$1,537,465.88` (**+294,555.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,801,821.40` vs AEMO Baseline `A$1,507,542.27` (**+294,279.12**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,875.72` vs AEMO Baseline `A$50,969.13` (**-6,093.41**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,855,813.67` (`756.4 MWh`) vs AEMO Baseline `A$1,565,689.63` (`694.7 MWh`) (**+290,124.04**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.74 | 10.09 | -26.6% |
| QLD1 | 11.78 | 8.76 | -25.6% |
| SA1 | 33.76 | 27.84 | -17.5% |
| TAS1 | 18.24 | 13.86 | -24.0% |
| VIC1 | 26.33 | 18.85 | -28.4% |
