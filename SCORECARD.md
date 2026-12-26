## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4917` (`v3`: 825 · `v4`: 1516 · `v5`: 2576)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,018,489.78` vs AEMO Baseline `A$1,665,900.13` (**+352,589.65**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,982,800.99` vs AEMO Baseline `A$1,631,893.75` (**+350,907.23**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,361.28` vs AEMO Baseline `A$55,590.91` (**-6,229.64**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,991,965.96` (`19.0 MWh`) vs AEMO Baseline `A$1,670,340.52` (`296.7 MWh`) (**+321,625.45**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.64 | 9.49 | -24.9% |
| QLD1 | 10.71 | 8.01 | -25.2% |
| SA1 | 28.68 | 23.80 | -17.0% |
| TAS1 | 19.38 | 13.32 | -31.2% |
| VIC1 | 23.19 | 16.65 | -28.2% |
