## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2895` (`v3`: 825 · `v4`: 1516 · `v5`: 554)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,271,097.27` vs AEMO Baseline `A$1,037,267.35` (**+233,829.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,250,253.21` vs AEMO Baseline `A$1,016,127.29` (**+234,125.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,931.87` vs AEMO Baseline `A$37,890.64` (**-4,958.77**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,292,489.20` (`702.6 MWh`) vs AEMO Baseline `A$1,074,732.00` (`856.5 MWh`) (**+217,757.20**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.78 | 11.17 | -29.2% |
| QLD1 | 13.68 | 10.10 | -26.2% |
| SA1 | 38.10 | 32.13 | -15.7% |
| TAS1 | 14.85 | 11.85 | -20.2% |
| VIC1 | 15.14 | 12.47 | -17.7% |
