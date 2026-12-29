## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5725` (`v3`: 825 · `v4`: 1516 · `v5`: 3384)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,338,478.72` vs AEMO Baseline `A$1,945,091.97` (**+393,386.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,295,738.82` vs AEMO Baseline `A$1,904,957.49` (**+390,781.33**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,337.55` vs AEMO Baseline `A$64,892.59` (**-8,555.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,326,860.14` (`236.9 MWh`) vs AEMO Baseline `A$1,945,834.41` (`247.2 MWh`) (**+381,025.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.12 | 9.25 | -23.7% |
| QLD1 | 10.78 | 8.08 | -25.0% |
| SA1 | 27.39 | 22.12 | -19.2% |
| TAS1 | 20.01 | 13.78 | -31.1% |
| VIC1 | 23.86 | 17.14 | -28.2% |
