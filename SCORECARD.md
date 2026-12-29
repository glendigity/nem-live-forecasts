## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5543` (`v3`: 825 · `v4`: 1516 · `v5`: 3202)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,219,996.40` vs AEMO Baseline `A$1,842,469.82` (**+377,526.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,179,373.09` vs AEMO Baseline `A$1,804,341.66` (**+375,031.43**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$53,489.56` vs AEMO Baseline `A$61,040.56` (**-7,551.01**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,222,262.85` (`290.4 MWh`) vs AEMO Baseline `A$1,845,595.92` (`215.6 MWh`) (**+376,666.92**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.18 | 9.26 | -23.9% |
| QLD1 | 10.41 | 7.87 | -24.4% |
| SA1 | 27.85 | 22.51 | -19.2% |
| TAS1 | 19.21 | 13.27 | -30.9% |
| VIC1 | 22.63 | 16.22 | -28.3% |
