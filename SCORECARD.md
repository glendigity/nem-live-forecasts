## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3663` (`v3`: 825 · `v4`: 1516 · `v5`: 1322)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,588,389.08` vs AEMO Baseline `A$1,323,204.49` (**+265,184.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,561,314.78` vs AEMO Baseline `A$1,296,097.95` (**+265,216.82**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$40,969.49` vs AEMO Baseline `A$46,935.86` (**-5,966.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,592,342.48` (`718.4 MWh`) vs AEMO Baseline `A$1,335,379.68` (`637.9 MWh`) (**+256,962.80**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.16 | 10.24 | -27.7% |
| QLD1 | 12.10 | 8.98 | -25.8% |
| SA1 | 35.12 | 29.02 | -17.4% |
| TAS1 | 16.80 | 12.94 | -23.0% |
| VIC1 | 20.83 | 15.45 | -25.8% |
