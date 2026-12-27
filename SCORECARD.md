## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5070` (`v3`: 825 · `v4`: 1516 · `v5`: 2729)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,039,017.33` vs AEMO Baseline `A$1,688,563.82` (**+350,453.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,001,766.85` vs AEMO Baseline `A$1,653,108.98` (**+348,657.87**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,551.74` vs AEMO Baseline `A$57,076.68` (**-6,524.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,090,036.71` (`840.9 MWh`) vs AEMO Baseline `A$1,745,119.33` (`819.9 MWh`) (**+344,917.38**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.56 | 9.47 | -24.6% |
| QLD1 | 10.66 | 8.00 | -25.0% |
| SA1 | 28.07 | 23.30 | -17.0% |
| TAS1 | 19.11 | 13.27 | -30.6% |
| VIC1 | 22.72 | 16.39 | -27.9% |
