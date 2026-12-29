## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5580` (`v3`: 825 · `v4`: 1516 · `v5`: 3239)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,234,116.63` vs AEMO Baseline `A$1,854,834.17` (**+379,282.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,192,843.81` vs AEMO Baseline `A$1,815,995.28` (**+376,848.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$54,312.44` vs AEMO Baseline `A$61,895.48` (**-7,583.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,251,892.50` (`521.3 MWh`) vs AEMO Baseline `A$1,880,119.57` (`608.3 MWh`) (**+371,772.93**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.16 | 9.26 | -23.8% |
| QLD1 | 10.53 | 7.94 | -24.6% |
| SA1 | 27.78 | 22.45 | -19.2% |
| TAS1 | 19.35 | 13.37 | -30.9% |
| VIC1 | 23.16 | 16.61 | -28.3% |
