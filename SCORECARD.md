## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5827` (`v3`: 825 · `v4`: 1516 · `v5`: 3486)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,321,645.28` vs AEMO Baseline `A$1,940,925.69` (**+380,719.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,278,488.88` vs AEMO Baseline `A$1,900,602.24` (**+377,886.64**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,038.44` vs AEMO Baseline `A$66,625.37` (**-8,586.92**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,340,437.66` (`443.1 MWh`) vs AEMO Baseline `A$1,957,385.22` (`309.8 MWh`) (**+383,052.44**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.03 | 9.26 | -23.1% |
| QLD1 | 10.73 | 8.04 | -25.0% |
| SA1 | 27.30 | 22.07 | -19.1% |
| TAS1 | 20.03 | 13.67 | -31.8% |
| VIC1 | 23.55 | 16.91 | -28.2% |
