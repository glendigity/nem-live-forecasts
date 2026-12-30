## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5838` (`v3`: 825 · `v4`: 1516 · `v5`: 3497)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,315,303.52` vs AEMO Baseline `A$1,936,126.44` (**+379,177.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,271,985.85` vs AEMO Baseline `A$1,895,619.66` (**+376,366.19**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,133.11` vs AEMO Baseline `A$66,719.90` (**-8,586.79**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,342,188.93` (`591.8 MWh`) vs AEMO Baseline `A$1,959,715.09` (`478.8 MWh`) (**+382,473.84**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.02 | 9.26 | -23.0% |
| QLD1 | 10.73 | 8.04 | -25.1% |
| SA1 | 27.26 | 22.04 | -19.1% |
| TAS1 | 20.01 | 13.66 | -31.7% |
| VIC1 | 23.51 | 16.89 | -28.2% |
