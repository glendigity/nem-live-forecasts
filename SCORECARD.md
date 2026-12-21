## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3551` (`v3`: 825 · `v4`: 1516 · `v5`: 1210)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,510,628.84` vs AEMO Baseline `A$1,256,288.90` (**+254,339.95**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,484,933.43` vs AEMO Baseline `A$1,230,651.95` (**+254,281.48**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,822.64` vs AEMO Baseline `A$44,822.69` (**-6,000.05**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,513,215.41` (`269.8 MWh`) vs AEMO Baseline `A$1,263,451.30` (`258.8 MWh`) (**+249,764.11**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.41 | 10.35 | -28.2% |
| QLD1 | 12.34 | 9.13 | -26.0% |
| SA1 | 33.90 | 27.93 | -17.6% |
| TAS1 | 16.24 | 12.47 | -23.2% |
| VIC1 | 17.71 | 13.06 | -26.2% |
