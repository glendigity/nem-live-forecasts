## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5002` (`v3`: 825 · `v4`: 1516 · `v5`: 2661)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,022,296.85` vs AEMO Baseline `A$1,677,569.24` (**+344,727.60**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,985,768.99` vs AEMO Baseline `A$1,643,016.40` (**+342,752.59**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,694.93` vs AEMO Baseline `A$56,138.36` (**-6,443.43**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,037,791.67` (`659.6 MWh`) vs AEMO Baseline `A$1,698,273.57` (`406.3 MWh`) (**+339,518.10**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.52 | 9.41 | -24.8% |
| QLD1 | 10.59 | 7.93 | -25.2% |
| SA1 | 28.31 | 23.48 | -17.1% |
| TAS1 | 19.19 | 13.24 | -31.0% |
| VIC1 | 22.89 | 16.46 | -28.1% |
