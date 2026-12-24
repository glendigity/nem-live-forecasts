## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4180` (`v3`: 825 · `v4`: 1516 · `v5`: 1839)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,855,746.26` vs AEMO Baseline `A$1,562,006.69` (**+293,739.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,824,438.35` vs AEMO Baseline `A$1,531,531.83` (**+292,906.52**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,770.85` vs AEMO Baseline `A$51,909.05` (**-6,138.20**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,877,824.44` (`635.0 MWh`) vs AEMO Baseline `A$1,579,203.63` (`297.4 MWh`) (**+298,620.81**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.55 | 9.97 | -26.4% |
| QLD1 | 11.59 | 8.63 | -25.6% |
| SA1 | 32.68 | 27.04 | -17.3% |
| TAS1 | 19.45 | 13.72 | -29.5% |
| VIC1 | 25.28 | 18.13 | -28.3% |
