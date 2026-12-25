## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4438` (`v3`: 825 · `v4`: 1516 · `v5`: 2097)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,904,097.06` vs AEMO Baseline `A$1,592,564.53` (**+311,532.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,871,333.99` vs AEMO Baseline `A$1,560,790.51` (**+310,543.47**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,023.35` vs AEMO Baseline `A$53,148.81` (**-6,125.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,919,070.75` (`555.3 MWh`) vs AEMO Baseline `A$1,613,961.27` (`445.9 MWh`) (**+305,109.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.15 | 9.78 | -25.7% |
| QLD1 | 11.29 | 8.41 | -25.6% |
| SA1 | 31.09 | 25.77 | -17.1% |
| TAS1 | 19.34 | 13.72 | -29.0% |
| VIC1 | 24.85 | 17.80 | -28.4% |
