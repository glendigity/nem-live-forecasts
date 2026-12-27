## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5203` (`v3`: 825 · `v4`: 1516 · `v5`: 2862)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,123,832.43` vs AEMO Baseline `A$1,745,195.35` (**+378,637.08**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,085,758.59` vs AEMO Baseline `A$1,709,207.18` (**+376,551.41**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,058.26` vs AEMO Baseline `A$58,171.07` (**-7,112.81**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,129,941.03` (`64.9 MWh`) vs AEMO Baseline `A$1,764,383.53` (`291.6 MWh`) (**+365,557.50**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.49 | 9.40 | -24.8% |
| QLD1 | 10.56 | 7.93 | -24.9% |
| SA1 | 27.73 | 22.93 | -17.3% |
| TAS1 | 18.88 | 13.11 | -30.6% |
| VIC1 | 22.49 | 16.17 | -28.1% |
