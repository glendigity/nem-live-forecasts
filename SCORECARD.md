## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3646` (`v3`: 825 · `v4`: 1516 · `v5`: 1305)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,536,626.13` vs AEMO Baseline `A$1,286,870.38` (**+249,755.74**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,509,990.71` vs AEMO Baseline `A$1,260,180.52` (**+249,810.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,817.55` vs AEMO Baseline `A$45,771.01` (**-5,953.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,531,875.11` (`454.2 MWh`) vs AEMO Baseline `A$1,283,077.80` (`337.4 MWh`) (**+248,797.31**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.19 | 10.24 | -27.8% |
| QLD1 | 12.14 | 8.99 | -25.9% |
| SA1 | 33.68 | 27.68 | -17.8% |
| TAS1 | 16.77 | 12.89 | -23.2% |
| VIC1 | 19.07 | 13.78 | -27.8% |
