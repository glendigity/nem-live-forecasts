## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4752` (`v3`: 825 · `v4`: 1516 · `v5`: 2411)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,936,384.73` vs AEMO Baseline `A$1,615,136.32` (**+321,248.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,902,032.61` vs AEMO Baseline `A$1,582,089.75` (**+319,942.86**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,680.35` vs AEMO Baseline `A$54,863.16` (**-6,182.81**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,950,712.96` (`772.4 MWh`) vs AEMO Baseline `A$1,636,952.91` (`699.4 MWh`) (**+313,760.05**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.79 | 9.57 | -25.2% |
| QLD1 | 10.81 | 8.07 | -25.3% |
| SA1 | 29.33 | 24.36 | -17.0% |
| TAS1 | 19.70 | 13.54 | -31.3% |
| VIC1 | 23.71 | 17.01 | -28.3% |
