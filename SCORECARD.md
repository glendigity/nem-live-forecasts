## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4415` (`v3`: 825 · `v4`: 1516 · `v5`: 2074)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,895,498.56` vs AEMO Baseline `A$1,585,080.20` (**+310,418.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,862,885.49` vs AEMO Baseline `A$1,553,431.18` (**+309,454.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,835.57` vs AEMO Baseline `A$52,960.59` (**-6,125.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,910,421.52` (`417.0 MWh`) vs AEMO Baseline `A$1,605,832.34` (`330.6 MWh`) (**+304,589.17**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.18 | 9.77 | -25.9% |
| QLD1 | 11.35 | 8.44 | -25.6% |
| SA1 | 31.21 | 25.86 | -17.1% |
| TAS1 | 19.19 | 13.68 | -28.8% |
| VIC1 | 24.75 | 17.77 | -28.2% |
