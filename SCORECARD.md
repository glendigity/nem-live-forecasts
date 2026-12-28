## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5392` (`v3`: 825 · `v4`: 1516 · `v5`: 3051)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,177,143.60` vs AEMO Baseline `A$1,787,909.81` (**+389,233.79**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,137,611.88` vs AEMO Baseline `A$1,750,795.16` (**+386,816.72**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,037.40` vs AEMO Baseline `A$59,271.84` (**-7,234.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,145,109.44` (`124.3 MWh`) vs AEMO Baseline `A$1,781,489.42` (`259.9 MWh`) (**+363,620.02**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.33 | 9.35 | -24.1% |
| QLD1 | 10.52 | 7.94 | -24.5% |
| SA1 | 28.03 | 22.58 | -19.5% |
| TAS1 | 18.57 | 12.93 | -30.3% |
| VIC1 | 22.04 | 15.87 | -28.0% |
