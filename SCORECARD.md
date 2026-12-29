## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5741` (`v3`: 825 · `v4`: 1516 · `v5`: 3400)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,336,221.73` vs AEMO Baseline `A$1,944,004.25` (**+392,217.48**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,293,407.02` vs AEMO Baseline `A$1,903,829.35` (**+389,577.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,420.12` vs AEMO Baseline `A$64,989.76` (**-8,569.64**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,337,165.50` (`239.3 MWh`) vs AEMO Baseline `A$1,956,184.40` (`253.6 MWh`) (**+380,981.11**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.11 | 9.24 | -23.7% |
| QLD1 | 10.77 | 8.07 | -25.0% |
| SA1 | 27.33 | 22.08 | -19.2% |
| TAS1 | 20.01 | 13.78 | -31.1% |
| VIC1 | 23.81 | 17.11 | -28.2% |
