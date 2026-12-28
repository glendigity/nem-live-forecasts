## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5287` (`v3`: 825 · `v4`: 1516 · `v5`: 2946)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,112,770.59` vs AEMO Baseline `A$1,746,451.95` (**+366,318.64**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,074,074.44` vs AEMO Baseline `A$1,710,020.63` (**+364,053.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,510.97` vs AEMO Baseline `A$58,639.67` (**-7,128.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,122,300.88` (`543.7 MWh`) vs AEMO Baseline `A$1,763,763.66` (`549.6 MWh`) (**+358,537.22**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.39 | 9.37 | -24.3% |
| QLD1 | 10.49 | 7.88 | -24.9% |
| SA1 | 27.81 | 22.69 | -18.4% |
| TAS1 | 18.75 | 13.04 | -30.5% |
| VIC1 | 22.29 | 16.01 | -28.2% |
