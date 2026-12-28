## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5475` (`v3`: 825 · `v4`: 1516 · `v5`: 3134)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,189,524.71` vs AEMO Baseline `A$1,815,224.68` (**+374,300.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,149,439.14` vs AEMO Baseline `A$1,777,600.76` (**+371,838.38**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,371.63` vs AEMO Baseline `A$59,648.54` (**-7,276.91**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,188,308.85` (`229.4 MWh`) vs AEMO Baseline `A$1,825,276.41` (`243.2 MWh`) (**+363,032.43**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.26 | 9.30 | -24.1% |
| QLD1 | 10.46 | 7.91 | -24.4% |
| SA1 | 27.74 | 22.41 | -19.2% |
| TAS1 | 18.77 | 13.02 | -30.6% |
| VIC1 | 21.99 | 15.85 | -27.9% |
