## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4507` (`v3`: 825 · `v4`: 1516 · `v5`: 2166)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,906,482.68` vs AEMO Baseline `A$1,596,105.31` (**+310,377.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,873,528.93` vs AEMO Baseline `A$1,564,163.15` (**+309,365.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,595.01` vs AEMO Baseline `A$53,721.33` (**-6,126.32**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,922,725.12` (`731.1 MWh`) vs AEMO Baseline `A$1,618,469.12` (`600.9 MWh`) (**+304,256.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.16 | 9.85 | -25.2% |
| QLD1 | 11.14 | 8.32 | -25.3% |
| SA1 | 30.72 | 25.50 | -17.0% |
| TAS1 | 19.41 | 13.74 | -29.2% |
| VIC1 | 24.79 | 17.74 | -28.4% |
