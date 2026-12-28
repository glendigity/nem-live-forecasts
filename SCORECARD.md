## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5492` (`v3`: 825 · `v4`: 1516 · `v5`: 3151)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,191,863.90` vs AEMO Baseline `A$1,816,625.48` (**+375,238.42**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,151,643.53` vs AEMO Baseline `A$1,778,966.76` (**+372,676.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,466.22` vs AEMO Baseline `A$59,743.49` (**-7,277.28**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,177,359.62` (`336.9 MWh`) vs AEMO Baseline `A$1,813,528.61` (`258.5 MWh`) (**+363,831.02**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.24 | 9.29 | -24.1% |
| QLD1 | 10.44 | 7.90 | -24.4% |
| SA1 | 27.76 | 22.42 | -19.2% |
| TAS1 | 18.82 | 13.04 | -30.7% |
| VIC1 | 21.99 | 15.85 | -27.9% |
