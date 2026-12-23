## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4147` (`v3`: 825 · `v4`: 1516 · `v5`: 1806)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,858,932.18` vs AEMO Baseline `A$1,562,113.77` (**+296,818.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,827,779.12` vs AEMO Baseline `A$1,531,655.58` (**+296,123.54**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,598.10` vs AEMO Baseline `A$51,738.71` (**-6,140.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,873,561.72` (`501.4 MWh`) vs AEMO Baseline `A$1,582,588.12` (`298.8 MWh`) (**+290,973.60**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.48 | 9.90 | -26.5% |
| QLD1 | 11.59 | 8.64 | -25.4% |
| SA1 | 32.92 | 27.23 | -17.3% |
| TAS1 | 19.51 | 13.78 | -29.4% |
| VIC1 | 25.41 | 18.22 | -28.3% |
