## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-03 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6712` (`v3`: 825 · `v4`: 1516 · `v5`: 4371)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,643,175.64` vs AEMO Baseline `A$2,149,663.63` (**+493,512.01**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,593,309.64` vs AEMO Baseline `A$2,103,641.62` (**+489,668.03**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,901.12` vs AEMO Baseline `A$75,130.43` (**-9,229.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,680,611.35` (`757.1 MWh`) vs AEMO Baseline `A$2,204,887.13` (`833.0 MWh`) (**+475,724.22**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.47 | 8.89 | -22.5% |
| QLD1 | 10.49 | 7.83 | -25.4% |
| SA1 | 26.05 | 21.31 | -18.2% |
| TAS1 | 18.89 | 13.21 | -30.1% |
| VIC1 | 21.77 | 15.51 | -28.8% |
