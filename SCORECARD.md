## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4642` (`v3`: 825 · `v4`: 1516 · `v5`: 2301)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,919,948.02` vs AEMO Baseline `A$1,602,511.44` (**+317,436.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,886,519.26` vs AEMO Baseline `A$1,570,135.95` (**+316,383.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,160.65` vs AEMO Baseline `A$54,290.29` (**-6,129.64**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,937,215.42` (`700.8 MWh`) vs AEMO Baseline `A$1,629,029.49` (`666.0 MWh`) (**+308,185.93**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.97 | 9.69 | -25.3% |
| QLD1 | 11.00 | 8.21 | -25.4% |
| SA1 | 29.94 | 24.85 | -17.0% |
| TAS1 | 19.23 | 13.58 | -29.4% |
| VIC1 | 24.17 | 17.31 | -28.4% |
