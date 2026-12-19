## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2847` (`v3`: 825 · `v4`: 1516 · `v5`: 506)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,264,152.15` vs AEMO Baseline `A$1,036,809.56` (**+227,342.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,243,541.42` vs AEMO Baseline `A$1,015,840.84` (**+227,700.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,749.12` vs AEMO Baseline `A$37,706.35` (**-4,957.22**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,280,351.64` (`704.8 MWh`) vs AEMO Baseline `A$1,062,645.58` (`782.1 MWh`) (**+217,706.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.93 | 11.28 | -29.2% |
| QLD1 | 13.84 | 10.20 | -26.3% |
| SA1 | 38.61 | 32.59 | -15.6% |
| TAS1 | 14.98 | 11.94 | -20.3% |
| VIC1 | 15.28 | 12.56 | -17.8% |
