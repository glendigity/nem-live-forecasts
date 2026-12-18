## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2613` (`v3`: 825 · `v4`: 1516 · `v5`: 272)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,215,558.75` vs AEMO Baseline `A$973,320.26` (**+242,238.49**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,196,351.01` vs AEMO Baseline `A$953,969.75` (**+242,381.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,287.39` vs AEMO Baseline `A$36,199.80` (**-4,912.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,214,425.48` (`453.5 MWh`) vs AEMO Baseline `A$995,468.76` (`663.9 MWh`) (**+218,956.72**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.40 | 11.45 | -30.2% |
| QLD1 | 14.53 | 10.58 | -27.2% |
| SA1 | 41.10 | 34.62 | -15.8% |
| TAS1 | 15.49 | 12.08 | -22.0% |
| VIC1 | 15.47 | 12.54 | -19.0% |
