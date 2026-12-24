## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4351` (`v3`: 825 · `v4`: 1516 · `v5`: 2010)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,886,713.27` vs AEMO Baseline `A$1,579,680.90` (**+307,032.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,854,541.87` vs AEMO Baseline `A$1,548,590.21` (**+305,951.65**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,541.42` vs AEMO Baseline `A$52,691.60` (**-6,150.18**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,896,545.81` (`494.7 MWh`) vs AEMO Baseline `A$1,596,362.70` (`601.8 MWh`) (**+300,183.10**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.23 | 9.77 | -26.1% |
| QLD1 | 11.42 | 8.48 | -25.8% |
| SA1 | 31.59 | 26.15 | -17.2% |
| TAS1 | 19.23 | 13.69 | -28.8% |
| VIC1 | 24.81 | 17.85 | -28.0% |
