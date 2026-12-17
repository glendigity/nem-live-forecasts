## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2345` (`v3`: 825 · `v4`: 1516 · `v5`: 4)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,165,614.25` vs AEMO Baseline `A$927,399.50` (**+238,214.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,148,177.54` vs AEMO Baseline `A$909,637.59` (**+238,539.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,063.21` vs AEMO Baseline `A$33,858.00` (**-4,794.79**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,146,856.25` (`304.4 MWh`) vs AEMO Baseline `A$946,446.56` (`530.4 MWh`) (**+200,409.70**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.67 | 11.43 | -31.4% |
| QLD1 | 14.72 | 10.73 | -27.1% |
| SA1 | 44.66 | 37.62 | -15.8% |
| TAS1 | 15.82 | 12.20 | -22.9% |
| VIC1 | 16.01 | 12.86 | -19.7% |
