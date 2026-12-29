## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5558` (`v3`: 825 · `v4`: 1516 · `v5`: 3217)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,216,426.35` vs AEMO Baseline `A$1,843,843.11` (**+372,583.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,175,563.34` vs AEMO Baseline `A$1,805,432.87` (**+370,130.47**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$53,813.54` vs AEMO Baseline `A$61,268.96` (**-7,455.43**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,223,641.47` (`461.2 MWh`) vs AEMO Baseline `A$1,854,427.44` (`461.5 MWh`) (**+369,214.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.17 | 9.26 | -23.9% |
| QLD1 | 10.43 | 7.88 | -24.4% |
| SA1 | 27.82 | 22.49 | -19.2% |
| TAS1 | 19.22 | 13.30 | -30.8% |
| VIC1 | 22.67 | 16.26 | -28.3% |
