## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6396` (`v3`: 825 · `v4`: 1516 · `v5`: 4055)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,546,786.49` vs AEMO Baseline `A$2,099,046.95` (**+447,739.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,498,883.34` vs AEMO Baseline `A$2,054,478.42` (**+444,404.91**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,681.60` vs AEMO Baseline `A$72,486.27` (**-8,804.67**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,589,369.58` (`967.5 MWh`) vs AEMO Baseline `A$2,143,929.17` (`835.7 MWh`) (**+445,440.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.74 | 9.08 | -22.6% |
| QLD1 | 10.76 | 8.02 | -25.5% |
| SA1 | 26.56 | 21.49 | -19.1% |
| TAS1 | 19.30 | 13.50 | -30.1% |
| VIC1 | 22.47 | 16.03 | -28.7% |
