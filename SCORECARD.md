## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5521` (`v3`: 825 · `v4`: 1516 · `v5`: 3180)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,201,247.27` vs AEMO Baseline `A$1,827,931.24` (**+373,316.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,160,883.76` vs AEMO Baseline `A$1,790,072.52` (**+370,811.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,604.47` vs AEMO Baseline `A$60,022.64` (**-7,418.17**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,202,366.05` (`368.6 MWh`) vs AEMO Baseline `A$1,837,295.28` (`259.0 MWh`) (**+365,070.77**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.20 | 9.27 | -24.0% |
| QLD1 | 10.42 | 7.88 | -24.4% |
| SA1 | 27.94 | 22.57 | -19.2% |
| TAS1 | 19.09 | 13.18 | -30.9% |
| VIC1 | 22.21 | 15.99 | -28.0% |
