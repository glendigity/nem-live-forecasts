## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5345` (`v3`: 825 · `v4`: 1516 · `v5`: 3004)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,126,521.59` vs AEMO Baseline `A$1,753,109.64` (**+373,411.95**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,087,375.70` vs AEMO Baseline `A$1,716,286.66` (**+371,089.04**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,992.38` vs AEMO Baseline `A$59,134.47` (**-7,142.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,143,881.68` (`509.4 MWh`) vs AEMO Baseline `A$1,782,090.36` (`542.8 MWh`) (**+361,791.32**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.35 | 9.38 | -24.1% |
| QLD1 | 10.53 | 7.94 | -24.6% |
| SA1 | 28.16 | 22.71 | -19.3% |
| TAS1 | 18.63 | 12.98 | -30.3% |
| VIC1 | 22.13 | 15.94 | -28.0% |
