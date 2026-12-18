## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2590` (`v3`: 825 · `v4`: 1516 · `v5`: 249)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,206,714.19` vs AEMO Baseline `A$971,029.16` (**+235,685.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,187,648.12` vs AEMO Baseline `A$951,711.99` (**+235,936.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,221.85` vs AEMO Baseline `A$36,106.57` (**-4,884.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,206,400.24` (`590.5 MWh`) vs AEMO Baseline `A$984,415.61` (`683.4 MWh`) (**+221,984.63**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.42 | 11.48 | -30.1% |
| QLD1 | 14.61 | 10.63 | -27.2% |
| SA1 | 41.35 | 34.85 | -15.7% |
| TAS1 | 15.50 | 12.11 | -21.9% |
| VIC1 | 15.49 | 12.57 | -18.8% |
