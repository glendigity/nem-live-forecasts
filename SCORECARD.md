## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4501` (`v3`: 825 · `v4`: 1516 · `v5`: 2160)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,906,606.61` vs AEMO Baseline `A$1,596,407.65` (**+310,198.96**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,873,702.85` vs AEMO Baseline `A$1,564,523.83` (**+309,179.02**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,523.43` vs AEMO Baseline `A$53,649.86` (**-6,126.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,924,342.49` (`685.0 MWh`) vs AEMO Baseline `A$1,618,597.35` (`547.1 MWh`) (**+305,745.14**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.14 | 9.84 | -25.2% |
| QLD1 | 11.15 | 8.32 | -25.4% |
| SA1 | 30.76 | 25.53 | -17.0% |
| TAS1 | 19.39 | 13.73 | -29.2% |
| VIC1 | 24.81 | 17.76 | -28.4% |
