## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5702` (`v3`: 825 · `v4`: 1516 · `v5`: 3361)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,337,809.33` vs AEMO Baseline `A$1,944,496.61` (**+393,312.72**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,295,137.57` vs AEMO Baseline `A$1,904,420.46` (**+390,717.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,247.97` vs AEMO Baseline `A$64,776.06` (**-8,528.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,327,439.60` (`274.4 MWh`) vs AEMO Baseline `A$1,946,816.07` (`293.8 MWh`) (**+380,623.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.16 | 9.27 | -23.7% |
| QLD1 | 10.80 | 8.10 | -25.0% |
| SA1 | 27.48 | 22.19 | -19.2% |
| TAS1 | 19.83 | 13.69 | -31.0% |
| VIC1 | 23.95 | 17.21 | -28.2% |
