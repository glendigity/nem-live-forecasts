## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4699` (`v3`: 825 · `v4`: 1516 · `v5`: 2358)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,932,780.99` vs AEMO Baseline `A$1,611,532.95` (**+321,248.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,898,870.75` vs AEMO Baseline `A$1,578,824.12` (**+320,046.63**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,331.42` vs AEMO Baseline `A$54,460.58` (**-6,129.16**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,947,239.83` (`479.5 MWh`) vs AEMO Baseline `A$1,633,215.60` (`421.5 MWh`) (**+314,024.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.90 | 9.64 | -25.3% |
| QLD1 | 10.92 | 8.15 | -25.4% |
| SA1 | 29.64 | 24.60 | -17.0% |
| TAS1 | 19.32 | 13.57 | -29.8% |
| VIC1 | 23.92 | 17.15 | -28.3% |
