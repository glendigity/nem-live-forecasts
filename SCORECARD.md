## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3283` (`v3`: 825 · `v4`: 1516 · `v5`: 942)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,387,497.37` vs AEMO Baseline `A$1,129,231.10` (**+258,266.27**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,364,016.36` vs AEMO Baseline `A$1,105,805.21` (**+258,211.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,958.93` vs AEMO Baseline `A$42,727.71` (**-5,768.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,378,903.66` (`71.9 MWh`) vs AEMO Baseline `A$1,134,208.60` (`221.5 MWh`) (**+244,695.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.79 | 10.53 | -28.8% |
| QLD1 | 12.68 | 9.43 | -25.6% |
| SA1 | 34.66 | 29.15 | -15.9% |
| TAS1 | 14.88 | 11.59 | -22.1% |
| VIC1 | 15.87 | 12.21 | -23.1% |
