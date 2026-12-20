## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3119` (`v3`: 825 · `v4`: 1516 · `v5`: 778)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,314,353.71` vs AEMO Baseline `A$1,081,096.47` (**+233,257.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,291,748.35` vs AEMO Baseline `A$1,058,320.58` (**+233,427.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$34,292.01` vs AEMO Baseline `A$39,444.64` (**-5,152.63**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,344,739.79` (`904.6 MWh`) vs AEMO Baseline `A$1,112,172.96` (`809.5 MWh`) (**+232,566.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.19 | 10.87 | -28.5% |
| QLD1 | 13.12 | 9.74 | -25.8% |
| SA1 | 35.82 | 30.28 | -15.5% |
| TAS1 | 15.25 | 11.87 | -22.2% |
| VIC1 | 16.28 | 12.56 | -22.9% |
