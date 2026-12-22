## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3762` (`v3`: 825 · `v4`: 1516 · `v5`: 1421)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,832,546.37` vs AEMO Baseline `A$1,536,449.58` (**+296,096.79**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,803,786.08` vs AEMO Baseline `A$1,507,870.01` (**+295,916.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$43,064.10` vs AEMO Baseline `A$49,094.70` (**-6,030.60**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,799,871.42` (`42.5 MWh`) vs AEMO Baseline `A$1,518,634.51` (`125.7 MWh`) (**+281,236.91**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.94 | 10.12 | -27.4% |
| QLD1 | 11.96 | 8.87 | -25.8% |
| SA1 | 35.36 | 29.09 | -17.7% |
| TAS1 | 17.94 | 14.05 | -21.7% |
| VIC1 | 27.48 | 19.55 | -28.9% |
