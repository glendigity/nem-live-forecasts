## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4980` (`v3`: 825 · `v4`: 1516 · `v5`: 2639)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,021,867.45` vs AEMO Baseline `A$1,677,516.43` (**+344,351.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,985,604.07` vs AEMO Baseline `A$1,643,096.92` (**+342,507.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,608.50` vs AEMO Baseline `A$56,049.71` (**-6,441.21**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,035,228.27` (`449.2 MWh`) vs AEMO Baseline `A$1,699,107.65` (`283.4 MWh`) (**+336,120.62**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.56 | 9.44 | -24.8% |
| QLD1 | 10.63 | 7.95 | -25.2% |
| SA1 | 28.42 | 23.56 | -17.1% |
| TAS1 | 19.24 | 13.26 | -31.1% |
| VIC1 | 22.98 | 16.52 | -28.1% |
