## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2734` (`v3`: 825 · `v4`: 1516 · `v5`: 393)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,243,038.23` vs AEMO Baseline `A$1,021,063.50` (**+221,974.74**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,223,244.44` vs AEMO Baseline `A$1,001,036.10` (**+222,208.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,644.63` vs AEMO Baseline `A$36,646.33` (**-5,001.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,247,172.44` (`118.9 MWh`) vs AEMO Baseline `A$1,028,157.59` (`97.0 MWh`) (**+219,014.85**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.14 | 11.20 | -30.6% |
| QLD1 | 14.08 | 10.29 | -26.9% |
| SA1 | 39.83 | 33.50 | -15.9% |
| TAS1 | 15.20 | 11.91 | -21.6% |
| VIC1 | 15.59 | 12.60 | -19.2% |
