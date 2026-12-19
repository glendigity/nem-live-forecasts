## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2931` (`v3`: 825 · `v4`: 1516 · `v5`: 590)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,289,144.98` vs AEMO Baseline `A$1,049,639.88` (**+239,505.10**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,268,009.26` vs AEMO Baseline `A$1,028,316.49` (**+239,692.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,030.41` vs AEMO Baseline `A$38,026.14` (**-4,995.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,291,478.15` (`386.2 MWh`) vs AEMO Baseline `A$1,076,198.12` (`657.6 MWh`) (**+215,280.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.67 | 11.09 | -29.3% |
| QLD1 | 13.56 | 10.01 | -26.1% |
| SA1 | 37.72 | 31.79 | -15.7% |
| TAS1 | 14.80 | 11.77 | -20.5% |
| VIC1 | 15.20 | 12.42 | -18.3% |
