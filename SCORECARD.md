## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6408` (`v3`: 825 · `v4`: 1516 · `v5`: 4067)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,551,268.52` vs AEMO Baseline `A$2,098,298.41` (**+452,970.11**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,503,307.04` vs AEMO Baseline `A$2,053,720.08` (**+449,586.96**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,711.37` vs AEMO Baseline `A$72,518.97` (**-8,807.60**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,599,982.71` (`904.2 MWh`) vs AEMO Baseline `A$2,154,440.33` (`844.7 MWh`) (**+445,542.37**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.72 | 9.07 | -22.6% |
| QLD1 | 10.74 | 8.01 | -25.4% |
| SA1 | 26.52 | 21.45 | -19.1% |
| TAS1 | 19.28 | 13.48 | -30.1% |
| VIC1 | 22.45 | 16.00 | -28.7% |
