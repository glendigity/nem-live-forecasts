## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4575` (`v3`: 825 · `v4`: 1516 · `v5`: 2234)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,906,917.35` vs AEMO Baseline `A$1,598,712.99` (**+308,204.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,873,721.93` vs AEMO Baseline `A$1,566,520.84` (**+307,201.09**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,970.48` vs AEMO Baseline `A$54,096.87` (**-6,126.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,935,519.73` (`887.0 MWh`) vs AEMO Baseline `A$1,627,910.58` (`781.2 MWh`) (**+307,609.15**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.08 | 9.78 | -25.3% |
| QLD1 | 11.09 | 8.27 | -25.4% |
| SA1 | 30.32 | 25.17 | -17.0% |
| TAS1 | 19.27 | 13.67 | -29.1% |
| VIC1 | 24.51 | 17.55 | -28.4% |
