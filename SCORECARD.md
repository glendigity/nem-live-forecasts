## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2387` (`v3`: 825 · `v4`: 1516 · `v5`: 46)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,171,781.14` vs AEMO Baseline `A$940,360.86` (**+231,420.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,154,196.10` vs AEMO Baseline `A$922,423.95` (**+231,772.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,467.99` vs AEMO Baseline `A$34,259.83` (**-4,791.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,153,238.38` (`243.8 MWh`) vs AEMO Baseline `A$946,654.44` (`440.9 MWh`) (**+206,583.94**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.72 | 11.44 | -31.6% |
| QLD1 | 14.65 | 10.72 | -26.8% |
| SA1 | 44.11 | 37.12 | -15.8% |
| TAS1 | 15.74 | 12.13 | -22.9% |
| VIC1 | 15.97 | 12.82 | -19.7% |
