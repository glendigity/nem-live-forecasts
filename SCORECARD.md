## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5906` (`v3`: 825 · `v4`: 1516 · `v5`: 3565)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,352,750.44` vs AEMO Baseline `A$1,952,333.14` (**+400,417.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,308,673.16` vs AEMO Baseline `A$1,911,124.12` (**+397,549.03**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,871.56` vs AEMO Baseline `A$67,514.93` (**-8,643.38**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,394,148.21` (`740.3 MWh`) vs AEMO Baseline `A$2,000,958.11` (`708.2 MWh`) (**+393,190.10**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.13 | 9.33 | -23.1% |
| QLD1 | 10.97 | 8.15 | -25.7% |
| SA1 | 27.03 | 21.87 | -19.1% |
| TAS1 | 19.96 | 13.69 | -31.4% |
| VIC1 | 23.35 | 16.78 | -28.2% |
