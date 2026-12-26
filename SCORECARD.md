## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4912` (`v3`: 825 · `v4`: 1516 · `v5`: 2571)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,009,990.80` vs AEMO Baseline `A$1,657,954.25` (**+352,036.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,974,415.56` vs AEMO Baseline `A$1,624,047.88` (**+350,367.68**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,346.16` vs AEMO Baseline `A$55,567.05` (**-6,220.90**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,990,344.91` (`125.4 MWh`) vs AEMO Baseline `A$1,670,999.45` (`405.2 MWh`) (**+319,345.46**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.64 | 9.49 | -24.9% |
| QLD1 | 10.71 | 8.00 | -25.3% |
| SA1 | 28.71 | 23.82 | -17.0% |
| TAS1 | 19.39 | 13.33 | -31.3% |
| VIC1 | 23.21 | 16.66 | -28.2% |
