## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2643` (`v3`: 825 · `v4`: 1516 · `v5`: 302)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,225,190.98` vs AEMO Baseline `A$986,069.66` (**+239,121.33**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,205,809.50` vs AEMO Baseline `A$966,544.15` (**+239,265.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,381.21` vs AEMO Baseline `A$36,296.25` (**-4,915.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,217,426.73` (`281.8 MWh`) vs AEMO Baseline `A$998,286.38` (`490.8 MWh`) (**+219,140.35**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.34 | 11.40 | -30.3% |
| QLD1 | 14.43 | 10.52 | -27.1% |
| SA1 | 40.71 | 34.29 | -15.8% |
| TAS1 | 15.42 | 12.02 | -22.0% |
| VIC1 | 15.47 | 12.51 | -19.1% |
