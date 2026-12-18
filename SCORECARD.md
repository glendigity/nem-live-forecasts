## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2572` (`v3`: 825 · `v4`: 1516 · `v5`: 231)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,205,333.68` vs AEMO Baseline `A$971,370.84` (**+233,962.84**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,186,432.58` vs AEMO Baseline `A$952,203.66` (**+234,228.92**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,101.38` vs AEMO Baseline `A$35,975.57` (**-4,874.18**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,200,421.68` (`488.5 MWh`) vs AEMO Baseline `A$980,189.14` (`612.0 MWh`) (**+220,232.54**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.42 | 11.45 | -30.3% |
| QLD1 | 14.61 | 10.63 | -27.2% |
| SA1 | 41.63 | 35.08 | -15.7% |
| TAS1 | 15.53 | 12.14 | -21.9% |
| VIC1 | 15.55 | 12.62 | -18.8% |
