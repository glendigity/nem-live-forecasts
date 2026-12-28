## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5257` (`v3`: 825 · `v4`: 1516 · `v5`: 2916)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,123,830.67` vs AEMO Baseline `A$1,745,510.23` (**+378,320.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,085,401.18` vs AEMO Baseline `A$1,709,247.05` (**+376,154.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,238.32` vs AEMO Baseline `A$58,368.19` (**-7,129.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,124,016.90` (`297.9 MWh`) vs AEMO Baseline `A$1,759,460.41` (`411.3 MWh`) (**+364,556.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.43 | 9.38 | -24.5% |
| QLD1 | 10.53 | 7.91 | -24.9% |
| SA1 | 27.61 | 22.77 | -17.5% |
| TAS1 | 18.79 | 13.07 | -30.4% |
| VIC1 | 22.34 | 16.06 | -28.1% |
