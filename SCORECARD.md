## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6390` (`v3`: 825 · `v4`: 1516 · `v5`: 4049)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,546,148.10` vs AEMO Baseline `A$2,098,175.36` (**+447,972.74**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,498,271.42` vs AEMO Baseline `A$2,053,648.50` (**+444,622.91**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,672.33` vs AEMO Baseline `A$72,480.17` (**-8,807.85**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,577,014.45` (`976.5 MWh`) vs AEMO Baseline `A$2,133,036.93` (`880.9 MWh`) (**+443,977.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.75 | 9.09 | -22.6% |
| QLD1 | 10.77 | 8.02 | -25.5% |
| SA1 | 26.56 | 21.50 | -19.0% |
| TAS1 | 19.30 | 13.50 | -30.1% |
| VIC1 | 22.48 | 16.03 | -28.7% |
