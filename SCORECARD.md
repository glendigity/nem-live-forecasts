## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3353` (`v3`: 825 · `v4`: 1516 · `v5`: 1012)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,386,734.10` vs AEMO Baseline `A$1,133,363.11` (**+253,370.99**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,362,742.68` vs AEMO Baseline `A$1,109,578.26` (**+253,164.42**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,313.89` vs AEMO Baseline `A$43,118.79` (**-5,804.90**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,396,355.80` (`421.2 MWh`) vs AEMO Baseline `A$1,141,017.76` (`250.2 MWh`) (**+255,338.04**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.84 | 10.67 | -28.1% |
| QLD1 | 12.73 | 9.41 | -26.0% |
| SA1 | 34.37 | 28.83 | -16.1% |
| TAS1 | 14.83 | 11.54 | -22.2% |
| VIC1 | 15.74 | 12.07 | -23.3% |
