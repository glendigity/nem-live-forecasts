## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3289` (`v3`: 825 · `v4`: 1516 · `v5`: 948)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,387,233.25` vs AEMO Baseline `A$1,129,893.33` (**+257,339.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,363,729.74` vs AEMO Baseline `A$1,106,449.72` (**+257,280.02**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,979.31` vs AEMO Baseline `A$42,756.67` (**-5,777.36**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,390,838.46` (`80.9 MWh`) vs AEMO Baseline `A$1,143,124.73` (`202.3 MWh`) (**+247,713.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.77 | 10.52 | -28.7% |
| QLD1 | 12.66 | 9.42 | -25.6% |
| SA1 | 34.62 | 29.12 | -15.9% |
| TAS1 | 14.88 | 11.59 | -22.1% |
| VIC1 | 15.85 | 12.20 | -23.1% |
