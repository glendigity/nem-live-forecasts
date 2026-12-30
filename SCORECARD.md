## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5960` (`v3`: 825 · `v4`: 1516 · `v5`: 3619)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,390,478.81` vs AEMO Baseline `A$1,968,864.08` (**+421,614.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,346,074.44` vs AEMO Baseline `A$1,927,509.65` (**+418,564.79**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,030.26` vs AEMO Baseline `A$68,820.41` (**-8,790.15**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,087.13` (`419.0 MWh`) vs AEMO Baseline `A$2,006,544.58` (`583.9 MWh`) (**+391,542.55**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.08 | 9.29 | -23.1% |
| QLD1 | 11.03 | 8.19 | -25.7% |
| SA1 | 26.90 | 21.75 | -19.1% |
| TAS1 | 19.87 | 13.63 | -31.4% |
| VIC1 | 23.24 | 16.69 | -28.2% |
