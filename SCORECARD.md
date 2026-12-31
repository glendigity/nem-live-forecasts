## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6087` (`v3`: 825 · `v4`: 1516 · `v5`: 3746)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,413,711.45` vs AEMO Baseline `A$2,017,346.32` (**+396,365.13**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,368,321.90` vs AEMO Baseline `A$1,974,798.95` (**+393,522.96**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,222.24` vs AEMO Baseline `A$70,038.61` (**-8,816.36**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,442,622.77` (`572.6 MWh`) vs AEMO Baseline `A$2,047,217.76` (`527.4 MWh`) (**+395,405.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.98 | 9.23 | -23.0% |
| QLD1 | 10.97 | 8.15 | -25.7% |
| SA1 | 26.67 | 21.57 | -19.1% |
| TAS1 | 19.76 | 13.68 | -30.8% |
| VIC1 | 22.97 | 16.50 | -28.2% |
