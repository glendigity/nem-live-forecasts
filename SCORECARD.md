## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6598` (`v3`: 825 · `v4`: 1516 · `v5`: 4257)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,618,691.29` vs AEMO Baseline `A$2,143,001.82` (**+475,689.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,569,488.52` vs AEMO Baseline `A$2,097,472.95` (**+472,015.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,211.55` vs AEMO Baseline `A$74,653.07` (**-9,441.52**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,634,700.08` (`597.1 MWh`) vs AEMO Baseline `A$2,172,126.02` (`545.6 MWh`) (**+462,574.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.55 | 8.93 | -22.6% |
| QLD1 | 10.54 | 7.86 | -25.4% |
| SA1 | 26.03 | 21.08 | -19.0% |
| TAS1 | 18.94 | 13.24 | -30.1% |
| VIC1 | 21.99 | 15.65 | -28.8% |
