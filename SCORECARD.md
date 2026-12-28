## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5333` (`v3`: 825 · `v4`: 1516 · `v5`: 2992)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,111,588.69` vs AEMO Baseline `A$1,742,265.58` (**+369,323.12**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,072,541.56` vs AEMO Baseline `A$1,705,517.59` (**+367,023.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,976.40` vs AEMO Baseline `A$59,115.34` (**-7,138.94**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,142,715.27` (`616.5 MWh`) vs AEMO Baseline `A$1,776,630.16` (`624.2 MWh`) (**+366,085.11**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.36 | 9.38 | -24.1% |
| QLD1 | 10.49 | 7.88 | -24.9% |
| SA1 | 28.18 | 22.75 | -19.3% |
| TAS1 | 18.64 | 12.98 | -30.4% |
| VIC1 | 22.16 | 15.96 | -28.0% |
