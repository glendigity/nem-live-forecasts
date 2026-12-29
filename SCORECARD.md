## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5656` (`v3`: 825 · `v4`: 1516 · `v5`: 3315)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,334,673.53` vs AEMO Baseline `A$1,940,111.70` (**+394,561.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,292,084.07` vs AEMO Baseline `A$1,900,161.29` (**+391,922.78**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,011.23` vs AEMO Baseline `A$63,959.39` (**-7,948.16**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,333,507.57` (`327.2 MWh`) vs AEMO Baseline `A$1,950,611.52` (`323.0 MWh`) (**+382,896.05**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.22 | 9.31 | -23.8% |
| QLD1 | 10.83 | 8.12 | -25.0% |
| SA1 | 27.63 | 22.32 | -19.2% |
| TAS1 | 19.61 | 13.59 | -30.7% |
| VIC1 | 24.14 | 17.34 | -28.2% |
