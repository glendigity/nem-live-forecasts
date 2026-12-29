## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5662` (`v3`: 825 · `v4`: 1516 · `v5`: 3321)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,335,199.04` vs AEMO Baseline `A$1,939,996.96` (**+395,202.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,292,601.24` vs AEMO Baseline `A$1,900,038.22` (**+392,563.02**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,048.25` vs AEMO Baseline `A$64,005.84` (**-7,957.59**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,333,559.17` (`318.2 MWh`) vs AEMO Baseline `A$1,951,322.80` (`330.6 MWh`) (**+382,236.37**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.21 | 9.30 | -23.8% |
| QLD1 | 10.82 | 8.11 | -25.0% |
| SA1 | 27.61 | 22.31 | -19.2% |
| TAS1 | 19.60 | 13.59 | -30.7% |
| VIC1 | 24.12 | 17.32 | -28.2% |
