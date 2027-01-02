## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-03 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6730` (`v3`: 825 · `v4`: 1516 · `v5`: 4389)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,649,274.12` vs AEMO Baseline `A$2,150,382.04` (**+498,892.08**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,599,333.12` vs AEMO Baseline `A$2,104,351.70` (**+494,981.42**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,945.37` vs AEMO Baseline `A$75,175.52` (**-9,230.16**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,682,575.53` (`675.7 MWh`) vs AEMO Baseline `A$2,209,366.88` (`824.0 MWh`) (**+473,208.65**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.46 | 8.88 | -22.5% |
| QLD1 | 10.48 | 7.82 | -25.4% |
| SA1 | 25.99 | 21.27 | -18.2% |
| TAS1 | 18.84 | 13.18 | -30.1% |
| VIC1 | 21.73 | 15.48 | -28.8% |
