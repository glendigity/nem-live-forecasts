## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4648` (`v3`: 825 · `v4`: 1516 · `v5`: 2307)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,922,838.05` vs AEMO Baseline `A$1,606,499.11` (**+316,338.94**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,889,342.63` vs AEMO Baseline `A$1,574,048.62` (**+315,294.01**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,175.36` vs AEMO Baseline `A$54,305.05` (**-6,129.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,936,911.15` (`645.2 MWh`) vs AEMO Baseline `A$1,628,825.96` (`601.4 MWh`) (**+308,085.19**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.97 | 9.68 | -25.3% |
| QLD1 | 10.99 | 8.20 | -25.4% |
| SA1 | 29.90 | 24.82 | -17.0% |
| TAS1 | 19.22 | 13.57 | -29.4% |
| VIC1 | 24.14 | 17.29 | -28.4% |
