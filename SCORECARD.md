## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6057` (`v3`: 825 · `v4`: 1516 · `v5`: 3716)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,407,637.99` vs AEMO Baseline `A$2,017,668.03` (**+389,969.97**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,362,462.46` vs AEMO Baseline `A$1,975,520.65` (**+386,941.81**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,063.16` vs AEMO Baseline `A$69,868.72` (**-8,805.56**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,430,477.72` (`486.5 MWh`) vs AEMO Baseline `A$2,034,291.76` (`225.5 MWh`) (**+396,185.96**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.02 | 9.23 | -23.2% |
| QLD1 | 10.93 | 8.12 | -25.7% |
| SA1 | 26.73 | 21.61 | -19.1% |
| TAS1 | 19.79 | 13.65 | -31.0% |
| VIC1 | 23.05 | 16.55 | -28.2% |
