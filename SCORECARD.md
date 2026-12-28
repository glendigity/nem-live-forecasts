## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5251` (`v3`: 825 · `v4`: 1516 · `v5`: 2910)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,124,122.10` vs AEMO Baseline `A$1,745,659.57` (**+378,462.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,085,734.28` vs AEMO Baseline `A$1,709,429.72` (**+376,304.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,212.60` vs AEMO Baseline `A$58,342.47` (**-7,129.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,123,806.45` (`276.2 MWh`) vs AEMO Baseline `A$1,759,176.03` (`397.3 MWh`) (**+364,630.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.44 | 9.38 | -24.6% |
| QLD1 | 10.54 | 7.92 | -24.9% |
| SA1 | 27.63 | 22.79 | -17.5% |
| TAS1 | 18.80 | 13.08 | -30.5% |
| VIC1 | 22.36 | 16.08 | -28.1% |
