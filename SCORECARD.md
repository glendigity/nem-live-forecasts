## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4975` (`v3`: 825 · `v4`: 1516 · `v5`: 2634)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,021,596.52` vs AEMO Baseline `A$1,677,283.06` (**+344,313.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,985,383.14` vs AEMO Baseline `A$1,642,905.21` (**+342,477.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,575.37` vs AEMO Baseline `A$56,010.65` (**-6,435.28**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,034,958.51` (`403.1 MWh`) vs AEMO Baseline `A$1,698,915.86` (`245.0 MWh`) (**+336,042.65**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.57 | 9.45 | -24.9% |
| QLD1 | 10.64 | 7.96 | -25.2% |
| SA1 | 28.44 | 23.58 | -17.1% |
| TAS1 | 19.26 | 13.27 | -31.1% |
| VIC1 | 23.00 | 16.53 | -28.1% |
