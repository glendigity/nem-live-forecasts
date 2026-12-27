## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5014` (`v3`: 825 · `v4`: 1516 · `v5`: 2673)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,021,289.13` vs AEMO Baseline `A$1,675,622.31` (**+345,666.82**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,984,594.61` vs AEMO Baseline `A$1,640,844.46` (**+343,750.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,807.54` vs AEMO Baseline `A$56,250.62` (**-6,443.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,040,899.99` (`763.1 MWh`) vs AEMO Baseline `A$1,700,586.94` (`563.6 MWh`) (**+340,313.05**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.51 | 9.41 | -24.8% |
| QLD1 | 10.59 | 7.92 | -25.1% |
| SA1 | 28.26 | 23.43 | -17.1% |
| TAS1 | 19.18 | 13.25 | -30.9% |
| VIC1 | 22.85 | 16.44 | -28.1% |
