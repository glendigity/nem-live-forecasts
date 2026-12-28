## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5486` (`v3`: 825 · `v4`: 1516 · `v5`: 3145)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,190,854.04` vs AEMO Baseline `A$1,816,077.76` (**+374,776.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,150,675.34` vs AEMO Baseline `A$1,778,428.85` (**+372,246.49**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,439.92` vs AEMO Baseline `A$59,716.69` (**-7,276.77**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,189,037.12` (`298.5 MWh`) vs AEMO Baseline `A$1,825,687.10` (`249.5 MWh`) (**+363,350.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.25 | 9.29 | -24.1% |
| QLD1 | 10.45 | 7.90 | -24.4% |
| SA1 | 27.69 | 22.37 | -19.2% |
| TAS1 | 18.81 | 13.04 | -30.7% |
| VIC1 | 21.97 | 15.84 | -27.9% |
