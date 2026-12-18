## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2649` (`v3`: 825 · `v4`: 1516 · `v5`: 308)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,230,997.48` vs AEMO Baseline `A$991,995.00` (**+239,002.48**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,211,542.24` vs AEMO Baseline `A$972,394.49` (**+239,147.75**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,390.29` vs AEMO Baseline `A$36,305.69` (**-4,915.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,211,428.54` (`201.8 MWh`) vs AEMO Baseline `A$998,142.61` (`409.5 MWh`) (**+213,285.94**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.32 | 11.38 | -30.3% |
| QLD1 | 14.40 | 10.51 | -27.0% |
| SA1 | 40.63 | 34.23 | -15.8% |
| TAS1 | 15.42 | 12.03 | -22.0% |
| VIC1 | 15.51 | 12.53 | -19.2% |
