## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5350` (`v3`: 825 · `v4`: 1516 · `v5`: 3009)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,132,938.82` vs AEMO Baseline `A$1,754,157.32` (**+378,781.50**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,093,751.27` vs AEMO Baseline `A$1,717,326.00` (**+376,425.27**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,995.10` vs AEMO Baseline `A$59,148.82` (**-7,153.71**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,142,656.17` (`464.2 MWh`) vs AEMO Baseline `A$1,780,863.95` (`533.8 MWh`) (**+361,792.22**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.35 | 9.37 | -24.1% |
| QLD1 | 10.53 | 7.94 | -24.6% |
| SA1 | 28.14 | 22.70 | -19.3% |
| TAS1 | 18.62 | 12.98 | -30.3% |
| VIC1 | 22.12 | 15.93 | -28.0% |
