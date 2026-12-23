## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4141` (`v3`: 825 · `v4`: 1516 · `v5`: 1800)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,859,310.87` vs AEMO Baseline `A$1,562,259.44` (**+297,051.43**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,828,200.95` vs AEMO Baseline `A$1,531,809.58` (**+296,391.37**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,551.01` vs AEMO Baseline `A$51,692.10` (**-6,141.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,873,704.94` (`461.7 MWh`) vs AEMO Baseline `A$1,582,774.46` (`291.1 MWh`) (**+290,930.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.47 | 9.89 | -26.5% |
| QLD1 | 11.57 | 8.63 | -25.4% |
| SA1 | 32.96 | 27.27 | -17.3% |
| TAS1 | 19.51 | 13.78 | -29.4% |
| VIC1 | 25.42 | 18.23 | -28.3% |
