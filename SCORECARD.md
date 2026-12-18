## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2745` (`v3`: 825 · `v4`: 1516 · `v5`: 404)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,242,287.27` vs AEMO Baseline `A$1,019,483.00` (**+222,804.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,222,468.48` vs AEMO Baseline `A$999,405.60` (**+223,062.88**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,723.58` vs AEMO Baseline `A$36,724.24` (**-5,000.66**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,246,256.65` (`141.9 MWh`) vs AEMO Baseline `A$1,026,508.95` (`126.3 MWh`) (**+219,747.71**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.12 | 11.21 | -30.5% |
| QLD1 | 14.06 | 10.28 | -26.9% |
| SA1 | 39.68 | 33.39 | -15.9% |
| TAS1 | 15.17 | 11.90 | -21.5% |
| VIC1 | 15.56 | 12.58 | -19.1% |
