## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2548` (`v3`: 825 · `v4`: 1516 · `v5`: 207)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,187,226.69` vs AEMO Baseline `A$975,638.37` (**+211,588.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,168,608.92` vs AEMO Baseline `A$956,588.12` (**+212,020.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,884.44` vs AEMO Baseline `A$35,712.60` (**-4,828.16**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,181,522.29` (`428.0 MWh`) vs AEMO Baseline `A$969,757.90` (`554.3 MWh`) (**+211,764.39**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.35 | 11.41 | -30.2% |
| QLD1 | 14.41 | 10.56 | -26.7% |
| SA1 | 42.02 | 35.40 | -15.8% |
| TAS1 | 15.56 | 12.10 | -22.2% |
| VIC1 | 15.60 | 12.62 | -19.1% |
