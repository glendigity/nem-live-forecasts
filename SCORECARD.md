## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4991` (`v3`: 825 · `v4`: 1516 · `v5`: 2650)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,022,434.71` vs AEMO Baseline `A$1,677,662.90` (**+344,771.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,986,023.52` vs AEMO Baseline `A$1,643,176.72` (**+342,846.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,637.35` vs AEMO Baseline `A$56,080.34` (**-6,442.98**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,035,769.46` (`552.1 MWh`) vs AEMO Baseline `A$1,699,237.31` (`344.9 MWh`) (**+336,532.15**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.54 | 9.43 | -24.8% |
| QLD1 | 10.61 | 7.94 | -25.2% |
| SA1 | 28.36 | 23.52 | -17.1% |
| TAS1 | 19.22 | 13.26 | -31.0% |
| VIC1 | 22.93 | 16.49 | -28.1% |
