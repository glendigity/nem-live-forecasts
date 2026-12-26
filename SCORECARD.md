## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4907` (`v3`: 825 · `v4`: 1516 · `v5`: 2566)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,997,610.49` vs AEMO Baseline `A$1,651,683.24` (**+345,927.26**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,962,169.65` vs AEMO Baseline `A$1,617,843.53` (**+344,326.12**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,347.55` vs AEMO Baseline `A$55,565.19` (**-6,217.63**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,989,101.32` (`271.2 MWh`) vs AEMO Baseline `A$1,671,291.33` (`477.5 MWh`) (**+317,809.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.65 | 9.50 | -24.9% |
| QLD1 | 10.72 | 8.01 | -25.3% |
| SA1 | 28.73 | 23.84 | -17.0% |
| TAS1 | 19.41 | 13.34 | -31.3% |
| VIC1 | 23.22 | 16.68 | -28.2% |
