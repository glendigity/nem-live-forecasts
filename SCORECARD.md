## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5458` (`v3`: 825 · `v4`: 1516 · `v5`: 3117)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,190,395.10` vs AEMO Baseline `A$1,815,392.44` (**+375,002.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,150,369.60` vs AEMO Baseline `A$1,777,835.45` (**+372,534.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,261.82` vs AEMO Baseline `A$59,567.51` (**-7,305.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,173,897.18` (`174.0 MWh`) vs AEMO Baseline `A$1,812,324.43` (`198.2 MWh`) (**+361,572.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.27 | 9.31 | -24.1% |
| QLD1 | 10.47 | 7.92 | -24.4% |
| SA1 | 27.81 | 22.45 | -19.3% |
| TAS1 | 18.64 | 12.97 | -30.4% |
| VIC1 | 22.06 | 15.90 | -27.9% |
