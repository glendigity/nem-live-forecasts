## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5118` (`v3`: 825 · `v4`: 1516 · `v5`: 2777)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,054,647.62` vs AEMO Baseline `A$1,696,724.26` (**+357,923.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,017,238.81` vs AEMO Baseline `A$1,661,186.08` (**+356,052.72**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,653.13` vs AEMO Baseline `A$57,179.36` (**-6,526.23**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,087,834.77` (`669.2 MWh`) vs AEMO Baseline `A$1,744,273.22` (`729.5 MWh`) (**+343,561.55**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.54 | 9.44 | -24.7% |
| QLD1 | 10.63 | 7.98 | -25.0% |
| SA1 | 27.90 | 23.15 | -17.0% |
| TAS1 | 19.00 | 13.18 | -30.6% |
| VIC1 | 22.60 | 16.30 | -27.9% |
