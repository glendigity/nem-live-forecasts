## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3400` (`v3`: 825 · `v4`: 1516 · `v5`: 1059)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,358,428.59` vs AEMO Baseline `A$1,096,399.94` (**+262,028.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,333,757.50` vs AEMO Baseline `A$1,071,926.35` (**+261,831.14**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,426.11` vs AEMO Baseline `A$44,247.92` (**-5,821.82**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,418,587.61` (`880.7 MWh`) vs AEMO Baseline `A$1,146,161.15` (`768.1 MWh`) (**+272,426.45**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.71 | 10.63 | -27.7% |
| QLD1 | 12.76 | 9.40 | -26.3% |
| SA1 | 34.64 | 28.63 | -17.4% |
| TAS1 | 14.98 | 11.59 | -22.7% |
| VIC1 | 15.90 | 12.23 | -23.1% |
