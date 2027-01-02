## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6671` (`v3`: 825 · `v4`: 1516 · `v5`: 4330)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,637,551.93` vs AEMO Baseline `A$2,148,335.60` (**+489,216.33**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,587,760.94` vs AEMO Baseline `A$2,102,330.26` (**+485,430.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,793.48` vs AEMO Baseline `A$75,025.00` (**-9,231.52**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,682,699.70` (`838.4 MWh`) vs AEMO Baseline `A$2,207,013.41` (`851.1 MWh`) (**+475,686.28**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.51 | 8.91 | -22.5% |
| QLD1 | 10.52 | 7.85 | -25.4% |
| SA1 | 26.18 | 21.42 | -18.2% |
| TAS1 | 18.98 | 13.28 | -30.1% |
| VIC1 | 21.88 | 15.59 | -28.8% |
