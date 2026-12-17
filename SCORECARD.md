## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2369` (`v3`: 825 · `v4`: 1516 · `v5`: 28)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,167,965.84` vs AEMO Baseline `A$934,753.49` (**+233,212.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,150,462.89` vs AEMO Baseline `A$916,891.58` (**+233,571.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,321.61` vs AEMO Baseline `A$34,111.72` (**-4,790.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,147,872.50` (`282.7 MWh`) vs AEMO Baseline `A$945,228.97` (`488.8 MWh`) (**+202,643.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.68 | 11.43 | -31.5% |
| QLD1 | 14.66 | 10.71 | -26.9% |
| SA1 | 44.34 | 37.33 | -15.8% |
| TAS1 | 15.74 | 12.14 | -22.9% |
| VIC1 | 15.99 | 12.84 | -19.7% |
