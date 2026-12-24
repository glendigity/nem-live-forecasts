## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4323` (`v3`: 825 · `v4`: 1516 · `v5`: 1982)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,885,841.97` vs AEMO Baseline `A$1,579,680.90` (**+306,161.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,853,728.90` vs AEMO Baseline `A$1,548,590.21` (**+305,138.68**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,438.51` vs AEMO Baseline `A$52,589.42` (**-6,150.91**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,898,012.49` (`541.2 MWh`) vs AEMO Baseline `A$1,597,696.25` (`601.8 MWh`) (**+300,316.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.29 | 9.82 | -26.1% |
| QLD1 | 11.47 | 8.51 | -25.8% |
| SA1 | 31.74 | 26.28 | -17.2% |
| TAS1 | 19.27 | 13.71 | -28.8% |
| VIC1 | 24.88 | 17.90 | -28.1% |
