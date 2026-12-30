## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6040` (`v3`: 825 · `v4`: 1516 · `v5`: 3699)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,402,773.71` vs AEMO Baseline `A$2,009,065.30` (**+393,708.40**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,357,794.42` vs AEMO Baseline `A$1,967,073.76` (**+390,720.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,907.58` vs AEMO Baseline `A$69,716.90` (**-8,809.32**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,427,453.81` (`381.7 MWh`) vs AEMO Baseline `A$2,029,219.79` (`127.0 MWh`) (**+398,234.02**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.03 | 9.23 | -23.3% |
| QLD1 | 10.94 | 8.13 | -25.7% |
| SA1 | 26.73 | 21.62 | -19.1% |
| TAS1 | 19.75 | 13.59 | -31.2% |
| VIC1 | 23.07 | 16.57 | -28.2% |
