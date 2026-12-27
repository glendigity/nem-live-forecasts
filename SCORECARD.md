## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4996` (`v3`: 825 · `v4`: 1516 · `v5`: 2655)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,022,434.71` vs AEMO Baseline `A$1,677,636.93` (**+344,797.78**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,985,998.52` vs AEMO Baseline `A$1,643,117.42` (**+342,881.10**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,649.90` vs AEMO Baseline `A$56,093.00` (**-6,443.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,037,432.24` (`575.1 MWh`) vs AEMO Baseline `A$1,699,122.43` (`375.6 MWh`) (**+338,309.81**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.53 | 9.42 | -24.8% |
| QLD1 | 10.61 | 7.93 | -25.2% |
| SA1 | 28.34 | 23.49 | -17.1% |
| TAS1 | 19.20 | 13.25 | -31.0% |
| VIC1 | 22.91 | 16.48 | -28.1% |
