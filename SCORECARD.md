## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2542` (`v3`: 825 · `v4`: 1516 · `v5`: 201)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,183,815.26` vs AEMO Baseline `A$974,688.53` (**+209,126.74**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,165,300.83` vs AEMO Baseline `A$955,721.62` (**+209,579.21**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,841.52` vs AEMO Baseline `A$35,675.90` (**-4,834.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,181,801.60` (`356.1 MWh`) vs AEMO Baseline `A$973,415.47` (`494.2 MWh`) (**+208,386.12**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.33 | 11.36 | -30.4% |
| QLD1 | 14.39 | 10.53 | -26.8% |
| SA1 | 42.12 | 35.47 | -15.8% |
| TAS1 | 15.58 | 12.09 | -22.4% |
| VIC1 | 15.62 | 12.62 | -19.2% |
