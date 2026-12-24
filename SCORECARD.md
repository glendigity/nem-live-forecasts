## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4288` (`v3`: 825 · `v4`: 1516 · `v5`: 1947)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,879,680.60` vs AEMO Baseline `A$1,577,111.84` (**+302,568.77**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,847,725.87` vs AEMO Baseline `A$1,546,062.82` (**+301,663.05**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,323.88` vs AEMO Baseline `A$52,473.30` (**-6,149.43**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,895,248.28` (`713.0 MWh`) vs AEMO Baseline `A$1,594,931.42` (`647.0 MWh`) (**+300,316.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.35 | 9.86 | -26.1% |
| QLD1 | 11.51 | 8.55 | -25.8% |
| SA1 | 31.96 | 26.46 | -17.2% |
| TAS1 | 19.34 | 13.74 | -29.0% |
| VIC1 | 25.03 | 17.99 | -28.1% |
