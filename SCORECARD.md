## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5189` (`v3`: 825 · `v4`: 1516 · `v5`: 2848)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,121,708.78` vs AEMO Baseline `A$1,741,583.67` (**+380,125.12**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,083,726.41` vs AEMO Baseline `A$1,705,670.49` (**+378,055.92**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,948.48` vs AEMO Baseline `A$58,027.92` (**-7,079.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,087,771.52` (`63.8 MWh`) vs AEMO Baseline `A$1,744,390.63` (`322.8 MWh`) (**+343,380.89**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.47 | 9.39 | -24.7% |
| QLD1 | 10.55 | 7.92 | -24.9% |
| SA1 | 27.77 | 22.97 | -17.3% |
| TAS1 | 18.89 | 13.11 | -30.6% |
| VIC1 | 22.50 | 16.19 | -28.1% |
