## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4838` (`v3`: 825 · `v4`: 1516 · `v5`: 2497)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,946,271.18` vs AEMO Baseline `A$1,621,254.04` (**+325,017.13**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,911,380.33` vs AEMO Baseline `A$1,587,722.67` (**+323,657.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,140.27` vs AEMO Baseline `A$55,342.66` (**-6,202.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,994,814.15` (`867.8 MWh`) vs AEMO Baseline `A$1,672,265.39` (`812.0 MWh`) (**+322,548.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.76 | 9.56 | -25.1% |
| QLD1 | 10.79 | 8.07 | -25.2% |
| SA1 | 28.98 | 24.07 | -16.9% |
| TAS1 | 19.62 | 13.47 | -31.4% |
| VIC1 | 23.46 | 16.84 | -28.2% |
