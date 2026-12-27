## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5153` (`v3`: 825 · `v4`: 1516 · `v5`: 2812)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,088,397.98` vs AEMO Baseline `A$1,719,445.10` (**+368,952.88**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,050,689.36` vs AEMO Baseline `A$1,683,723.59` (**+366,965.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,928.15` vs AEMO Baseline `A$57,487.09` (**-6,558.94**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,087,673.62` (`360.7 MWh`) vs AEMO Baseline `A$1,745,310.93` (`530.6 MWh`) (**+342,362.69**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.51 | 9.42 | -24.7% |
| QLD1 | 10.59 | 7.95 | -24.9% |
| SA1 | 27.81 | 23.07 | -17.0% |
| TAS1 | 18.94 | 13.15 | -30.6% |
| VIC1 | 22.52 | 16.25 | -27.9% |
