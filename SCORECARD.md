## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2762` (`v3`: 825 · `v4`: 1516 · `v5`: 421)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,245,873.60` vs AEMO Baseline `A$1,024,180.93` (**+221,692.67**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,225,946.48` vs AEMO Baseline `A$1,003,979.14` (**+221,967.33**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,933.99` vs AEMO Baseline `A$36,890.42` (**-4,956.43**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,246,084.12` (`141.5 MWh`) vs AEMO Baseline `A$1,026,014.48` (`108.5 MWh`) (**+220,069.65**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.11 | 11.23 | -30.3% |
| QLD1 | 14.02 | 10.27 | -26.8% |
| SA1 | 39.45 | 33.22 | -15.8% |
| TAS1 | 15.13 | 11.96 | -20.9% |
| VIC1 | 15.50 | 12.64 | -18.5% |
