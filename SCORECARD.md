## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2433` (`v3`: 825 · `v4`: 1516 · `v5`: 92)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,179,000.07` vs AEMO Baseline `A$948,944.79` (**+230,055.27**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,161,117.11` vs AEMO Baseline `A$930,766.22` (**+230,350.89**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,809.15` vs AEMO Baseline `A$34,653.05` (**-4,843.90**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,153,669.08` (`171.5 MWh`) vs AEMO Baseline `A$946,608.21` (`346.0 MWh`) (**+207,060.87**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.59 | 11.36 | -31.5% |
| QLD1 | 14.51 | 10.65 | -26.6% |
| SA1 | 43.46 | 36.57 | -15.9% |
| TAS1 | 15.73 | 12.14 | -22.8% |
| VIC1 | 15.99 | 12.84 | -19.7% |
