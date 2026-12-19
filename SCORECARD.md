## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2768` (`v3`: 825 · `v4`: 1516 · `v5`: 427)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,246,465.35` vs AEMO Baseline `A$1,025,190.26` (**+221,275.09**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,226,513.23` vs AEMO Baseline `A$1,004,955.14` (**+221,558.08**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,987.83` vs AEMO Baseline `A$36,920.85` (**-4,933.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,250,212.49` (`164.5 MWh`) vs AEMO Baseline `A$1,031,434.52` (`139.2 MWh`) (**+218,777.97**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.11 | 11.25 | -30.2% |
| QLD1 | 14.01 | 10.26 | -26.8% |
| SA1 | 39.42 | 33.20 | -15.8% |
| TAS1 | 15.13 | 11.98 | -20.9% |
| VIC1 | 15.51 | 12.65 | -18.4% |
