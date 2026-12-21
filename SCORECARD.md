## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3500` (`v3`: 825 · `v4`: 1516 · `v5`: 1159)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,499,648.26` vs AEMO Baseline `A$1,238,866.36` (**+260,781.89**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,474,260.76` vs AEMO Baseline `A$1,213,638.16` (**+260,622.59**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,731.23` vs AEMO Baseline `A$44,718.29` (**-5,987.05**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,505,973.30` (`286.1 MWh`) vs AEMO Baseline `A$1,258,494.80` (`367.7 MWh`) (**+247,478.50**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.50 | 10.46 | -27.9% |
| QLD1 | 12.49 | 9.23 | -26.1% |
| SA1 | 34.32 | 28.25 | -17.7% |
| TAS1 | 16.33 | 12.53 | -23.3% |
| VIC1 | 17.80 | 13.14 | -26.2% |
