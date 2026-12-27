## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5037` (`v3`: 825 · `v4`: 1516 · `v5`: 2696)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,026,015.15` vs AEMO Baseline `A$1,680,788.17` (**+345,226.98**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,988,987.49` vs AEMO Baseline `A$1,645,500.26` (**+343,487.23**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,282.42` vs AEMO Baseline `A$56,759.34` (**-6,476.93**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,058,083.54` (`969.9 MWh`) vs AEMO Baseline `A$1,716,016.93` (`883.4 MWh`) (**+342,066.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.60 | 9.49 | -24.7% |
| QLD1 | 10.68 | 8.01 | -25.0% |
| SA1 | 28.17 | 23.36 | -17.1% |
| TAS1 | 19.14 | 13.27 | -30.7% |
| VIC1 | 22.79 | 16.41 | -28.0% |
