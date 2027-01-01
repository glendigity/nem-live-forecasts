## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6474` (`v3`: 825 · `v4`: 1516 · `v5`: 4133)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,564,367.00` vs AEMO Baseline `A$2,104,735.98` (**+459,631.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,516,213.84` vs AEMO Baseline `A$2,060,040.98` (**+456,172.87**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,972.35` vs AEMO Baseline `A$72,780.58` (**-8,808.23**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,594,592.38` (`696.3 MWh`) vs AEMO Baseline `A$2,149,665.56` (`734.9 MWh`) (**+444,926.82**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.66 | 9.01 | -22.7% |
| QLD1 | 10.67 | 7.96 | -25.4% |
| SA1 | 26.29 | 21.27 | -19.1% |
| TAS1 | 19.11 | 13.36 | -30.1% |
| VIC1 | 22.25 | 15.87 | -28.7% |
