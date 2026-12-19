## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2883` (`v3`: 825 · `v4`: 1516 · `v5`: 542)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,269,143.10` vs AEMO Baseline `A$1,037,267.35` (**+231,875.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,248,324.05` vs AEMO Baseline `A$1,016,127.29` (**+232,196.76**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,901.26` vs AEMO Baseline `A$37,860.88` (**-4,959.63**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,294,349.64` (`729.7 MWh`) vs AEMO Baseline `A$1,076,598.90` (`856.5 MWh`) (**+217,750.74**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.80 | 11.20 | -29.2% |
| QLD1 | 13.72 | 10.12 | -26.2% |
| SA1 | 38.23 | 32.25 | -15.7% |
| TAS1 | 14.90 | 11.88 | -20.3% |
| VIC1 | 15.19 | 12.50 | -17.7% |
