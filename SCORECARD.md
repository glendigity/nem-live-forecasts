## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6051` (`v3`: 825 · `v4`: 1516 · `v5`: 3710)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,402,824.12` vs AEMO Baseline `A$2,013,012.92` (**+389,811.20**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,357,719.83` vs AEMO Baseline `A$1,970,938.04` (**+386,781.79**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,002.65` vs AEMO Baseline `A$69,808.60` (**-8,805.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,428,479.26` (`463.5 MWh`) vs AEMO Baseline `A$2,033,082.68` (`170.4 MWh`) (**+395,396.58**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.03 | 9.24 | -23.2% |
| QLD1 | 10.93 | 8.12 | -25.7% |
| SA1 | 26.71 | 21.60 | -19.1% |
| TAS1 | 19.79 | 13.64 | -31.1% |
| VIC1 | 23.05 | 16.55 | -28.2% |
