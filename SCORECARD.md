## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5281` (`v3`: 825 · `v4`: 1516 · `v5`: 2940)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,120,088.63` vs AEMO Baseline `A$1,746,727.95` (**+373,360.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,081,517.48` vs AEMO Baseline `A$1,710,331.44` (**+371,186.04**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,435.21` vs AEMO Baseline `A$58,563.68` (**-7,128.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,122,946.41` (`428.5 MWh`) vs AEMO Baseline `A$1,763,541.45` (`517.5 MWh`) (**+359,404.96**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.39 | 9.37 | -24.4% |
| QLD1 | 10.50 | 7.89 | -24.9% |
| SA1 | 27.61 | 22.70 | -17.8% |
| TAS1 | 18.75 | 13.05 | -30.4% |
| VIC1 | 22.29 | 16.03 | -28.1% |
