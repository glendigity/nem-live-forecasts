## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4238` (`v3`: 825 · `v4`: 1516 · `v5`: 1897)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,870,858.56` vs AEMO Baseline `A$1,574,942.95` (**+295,915.61**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,839,171.96` vs AEMO Baseline `A$1,544,092.95` (**+295,079.01**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,158.51` vs AEMO Baseline `A$52,308.60` (**-6,150.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,890,232.25` (`733.3 MWh`) vs AEMO Baseline `A$1,585,905.53` (`497.0 MWh`) (**+304,326.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.47 | 9.94 | -26.2% |
| QLD1 | 11.58 | 8.61 | -25.7% |
| SA1 | 32.26 | 26.71 | -17.2% |
| TAS1 | 19.46 | 13.80 | -29.1% |
| VIC1 | 25.21 | 18.10 | -28.2% |
