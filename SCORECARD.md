## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4901` (`v3`: 825 · `v4`: 1516 · `v5`: 2560)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,979,995.43` vs AEMO Baseline `A$1,636,593.90` (**+343,401.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,944,737.92` vs AEMO Baseline `A$1,602,912.53` (**+341,825.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,340.15` vs AEMO Baseline `A$55,557.92` (**-6,217.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,994,374.07` (`470.1 MWh`) vs AEMO Baseline `A$1,677,609.41` (`649.3 MWh`) (**+316,764.67**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.66 | 9.50 | -24.9% |
| QLD1 | 10.73 | 8.02 | -25.2% |
| SA1 | 28.76 | 23.85 | -17.1% |
| TAS1 | 19.42 | 13.35 | -31.3% |
| VIC1 | 23.24 | 16.69 | -28.2% |
