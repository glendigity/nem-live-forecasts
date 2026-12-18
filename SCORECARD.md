## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2700` (`v3`: 825 · `v4`: 1516 · `v5`: 359)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,243,057.54` vs AEMO Baseline `A$1,016,918.71` (**+226,138.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,223,377.91` vs AEMO Baseline `A$997,037.98` (**+226,339.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,503.70` vs AEMO Baseline `A$36,505.29` (**-5,001.59**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,219,799.69` (`58.8 MWh`) vs AEMO Baseline `A$1,002,370.23` (`105.5 MWh`) (**+217,429.45**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.20 | 11.24 | -30.6% |
| QLD1 | 14.19 | 10.36 | -27.0% |
| SA1 | 40.25 | 33.78 | -16.1% |
| TAS1 | 15.28 | 11.95 | -21.8% |
| VIC1 | 15.55 | 12.53 | -19.4% |
