## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2813` (`v3`: 825 · `v4`: 1516 · `v5`: 472)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,266,165.97` vs AEMO Baseline `A$1,043,462.41` (**+222,703.56**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,245,946.91` vs AEMO Baseline `A$1,022,935.35` (**+223,011.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,422.00` vs AEMO Baseline `A$37,331.35` (**-4,909.35**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,268,567.98` (`360.4 MWh`) vs AEMO Baseline `A$1,050,182.98` (`374.9 MWh`) (**+218,385.00**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.96 | 11.21 | -29.8% |
| QLD1 | 13.86 | 10.17 | -26.7% |
| SA1 | 39.01 | 32.91 | -15.7% |
| TAS1 | 15.03 | 11.96 | -20.5% |
| VIC1 | 15.39 | 12.61 | -18.1% |
