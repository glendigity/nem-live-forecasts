## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2907` (`v3`: 825 · `v4`: 1516 · `v5`: 566)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,274,882.63` vs AEMO Baseline `A$1,037,267.35` (**+237,615.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,253,980.24` vs AEMO Baseline `A$1,016,127.29` (**+237,852.96**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,965.50` vs AEMO Baseline `A$37,932.26` (**-4,966.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,291,888.77` (`639.3 MWh`) vs AEMO Baseline `A$1,076,650.37` (`856.5 MWh`) (**+215,238.40**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.74 | 11.14 | -29.2% |
| QLD1 | 13.64 | 10.07 | -26.2% |
| SA1 | 37.97 | 32.02 | -15.7% |
| TAS1 | 14.85 | 11.82 | -20.4% |
| VIC1 | 15.16 | 12.44 | -17.9% |
