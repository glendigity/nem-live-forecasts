## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4455` (`v3`: 825 · `v4`: 1516 · `v5`: 2114)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,905,196.77` vs AEMO Baseline `A$1,594,373.32` (**+310,823.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,872,418.01` vs AEMO Baseline `A$1,562,572.83` (**+309,845.19**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,136.87` vs AEMO Baseline `A$53,262.56` (**-6,125.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,921,176.00` (`569.7 MWh`) vs AEMO Baseline `A$1,615,885.28` (`470.3 MWh`) (**+305,290.72**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.15 | 9.79 | -25.5% |
| QLD1 | 11.25 | 8.38 | -25.5% |
| SA1 | 31.00 | 25.71 | -17.1% |
| TAS1 | 19.42 | 13.71 | -29.4% |
| VIC1 | 24.80 | 17.77 | -28.3% |
