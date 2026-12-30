## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5849` (`v3`: 825 · `v4`: 1516 · `v5`: 3508)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,317,153.11` vs AEMO Baseline `A$1,936,903.55` (**+380,249.56**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,273,608.97` vs AEMO Baseline `A$1,896,186.96` (**+377,422.01**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,196.62` vs AEMO Baseline `A$66,783.61` (**-8,586.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,353,625.66` (`750.5 MWh`) vs AEMO Baseline `A$1,963,424.35` (`622.1 MWh`) (**+390,201.31**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.04 | 9.29 | -22.8% |
| QLD1 | 10.84 | 8.08 | -25.5% |
| SA1 | 27.21 | 22.00 | -19.1% |
| TAS1 | 20.00 | 13.66 | -31.7% |
| VIC1 | 23.49 | 16.86 | -28.2% |
