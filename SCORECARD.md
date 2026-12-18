## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2740` (`v3`: 825 · `v4`: 1516 · `v5`: 399)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,242,287.27` vs AEMO Baseline `A$1,019,262.41` (**+223,024.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,222,468.48` vs AEMO Baseline `A$999,201.68` (**+223,266.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,682.33` vs AEMO Baseline `A$36,683.96` (**-5,001.63**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,247,697.64` (`141.9 MWh`) vs AEMO Baseline `A$1,028,677.82` (`127.7 MWh`) (**+219,019.81**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.12 | 11.20 | -30.5% |
| QLD1 | 14.07 | 10.28 | -26.9% |
| SA1 | 39.75 | 33.44 | -15.9% |
| TAS1 | 15.19 | 11.91 | -21.6% |
| VIC1 | 15.58 | 12.59 | -19.2% |
