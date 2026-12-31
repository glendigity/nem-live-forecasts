## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6139` (`v3`: 825 · `v4`: 1516 · `v5`: 3798)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,452,586.76` vs AEMO Baseline `A$2,041,506.70` (**+411,080.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,406,594.72` vs AEMO Baseline `A$1,998,400.19` (**+408,194.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,673.64` vs AEMO Baseline `A$70,533.75` (**-8,860.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,483,680.24` (`910.7 MWh`) vs AEMO Baseline `A$2,083,282.63` (`909.1 MWh`) (**+400,397.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.98 | 9.26 | -22.7% |
| QLD1 | 10.97 | 8.18 | -25.4% |
| SA1 | 26.78 | 21.78 | -18.7% |
| TAS1 | 19.68 | 13.67 | -30.5% |
| VIC1 | 22.87 | 16.43 | -28.2% |
