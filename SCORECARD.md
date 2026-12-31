## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6284` (`v3`: 825 · `v4`: 1516 · `v5`: 3943)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,507,773.78` vs AEMO Baseline `A$2,077,361.76` (**+430,412.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,460,936.87` vs AEMO Baseline `A$2,033,601.56` (**+427,335.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,893.32` vs AEMO Baseline `A$71,771.03` (**-8,877.71**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,520,980.94` (`134.5 MWh`) vs AEMO Baseline `A$2,103,875.87` (`307.8 MWh`) (**+417,105.07**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.87 | 9.16 | -22.8% |
| QLD1 | 10.88 | 8.09 | -25.6% |
| SA1 | 26.35 | 21.41 | -18.8% |
| TAS1 | 19.38 | 13.48 | -30.4% |
| VIC1 | 22.51 | 16.17 | -28.2% |
